# 3D modeling on Portal — SceneView + Filament

The Portal renders 3D scenes well via [SceneView](https://github.com/SceneView/sceneview-android), which wraps Google's Filament PBR renderer behind a Jetpack-Compose-native API. This doc captures hard-won lessons from building a real 3D scene on Portal hardware.

When to read this: anyone touching SceneView, Filament, or glTF models in a Portal app. The lessons here will save you many build/install/screenshot cycles.

## Contents

- [Validate the foundation before going deep](#validate-the-foundation-before-going-deep)
- [Setup](#setup)
  - [Dependency](#dependency)
  - [minSdk requirement](#minsdk-requirement)
- [The `Scene { }` composable basics](#the-scene---composable-basics)
- [Hard-won lessons](#hard-won-lessons)
  - [SceneView camera "spazzes out" when any node animates](#sceneview-camera-spazzes-out-when-any-node-animates)
  - [`ModelNode` with a shared `FilamentInstance` renders only one copy](#modelnode-with-a-shared-filamentinstance-renders-only-one-copy)
  - [glTF models have wildly varying intrinsic sizes — use `scaleToUnits`](#gltf-models-have-wildly-varying-intrinsic-sizes--use-scaletounits-not-raw-scale)
  - [glTF models often have auto-playing animations](#gltf-models-often-have-auto-playing-animations)
  - [`Scene` uses a `SceneScope` trailing-lambda receiver, not `childNodes`](#scene-uses-a-scenescope-trailing-lambda-receiver-not-childnodes)
  - [Overhead-camera world→screen axis mapping is not intuitive](#overhead-camera-worldscreen-axis-mapping-is-not-intuitive)
- [Sourcing CC0 / CC-BY 3D models](#sourcing-cc0--cc-by-3d-models)
- [Performance notes](#performance-notes)
- [Reference: working code](#reference-working-code)

## Validate the foundation before going deep

SceneView pulls in ~5-10 MB of Filament native libraries and brings real perf risk on lower-end devices. Before investing in a full 3D rewrite, ship a **smoke-test screen with a single spinning cube** under a directional light, install on Portal, and confirm it renders smoothly. If that works, the renderer is good. On Portal+ devices it does work — confirmed.

## Setup

### Dependency

```toml
# gradle/libs.versions.toml
[versions]
sceneview = "4.17.0"

[libraries]
sceneview = { group = "io.github.sceneview", name = "sceneview", version.ref = "sceneview" }
```

```kotlin
// app/build.gradle.kts
dependencies {
  implementation(libs.sceneview)
}
```

### minSdk requirement

SceneView 4.x bumps minSdk to 28 (Filament's prebuilt native libs target API 28+). The portal-samples template ships with minSdk 24 — bump it when pulling SceneView in:

```kotlin
defaultConfig {
  minSdk = 28
  targetSdk = 36
  ...
}
```

Portal devices comfortably run API 28+, so this is just a config tweak.

## The `Scene { }` composable basics

```kotlin
val engine = rememberEngine()
val materialLoader = rememberMaterialLoader(engine)
val modelLoader = rememberModelLoader(engine)
val cameraNode = rememberCameraNode(engine) {
  position = Float3(0f, 14f, -0.001f)
  lookAt(Float3(0f, 0f, 0f))
}

Scene(
    modifier = Modifier.fillMaxSize(),
    engine = engine,
    cameraNode = cameraNode,
    autoCenterContent = false,  // see "spazzy camera" lesson below
    autoFitContent = false,
) {
  // SceneScope receiver — call node composables here
  LightNode(type = LightManager.Type.DIRECTIONAL, direction = Float3(-0.5f, -1f, -0.3f))
  CubeNode(size = Float3(1f, 1f, 1f), materialInstance = mat, position = Float3(0f, 0f, 0f))
  ModelNode(modelInstance = bunny, scaleToUnits = 0.6f, position = Float3(2f, 0f, 0f))
}
```

The `SceneScope` receiver provides node composables: `CubeNode`, `SphereNode`, `CylinderNode`, `ConeNode`, `TorusNode`, `CapsuleNode`, `PlaneNode`, `ModelNode`, `LightNode`, `CameraNode`, `LineNode`, `PathNode`, `MeshNode`, `BillboardNode`, `TextNode`, `ImageNode`, `VideoNode`, `ViewNode`.

## Hard-won lessons

### SceneView camera "spazzes out" when any node animates

**Symptom:** the moment you start animating any 3D node (a tumbling dice, a moving pawn), the camera position visibly jitters, zooms, or re-aims every frame. Renders the scene unusable during interaction.

**Non-obvious cause:** SceneView's `Scene { }` composable defaults `autoCenterContent = true` and `autoFitContent = true`. Every time scene contents change (new node positions, rotations), Filament re-frames the camera to fit the bounding box of all rendered nodes. With a rotating dice changing its world-space bounding box every frame, the camera re-aims on every frame.

**Fix:** explicitly set both flags to false on the `Scene { }` composable:

```kotlin
Scene(
    modifier = Modifier.fillMaxSize(),
    engine = engine,
    cameraNode = cameraNode,
    autoCenterContent = false,
    autoFitContent = false,
) { ... }
```

This is one of the highest-impact "footgun" defaults in SceneView 4.x — if you're using a manually positioned camera, you almost always want both off.

### `ModelNode` with a shared `FilamentInstance` renders only one copy

**Symptom:** you call `ModelNode(modelInstance = sharedInstance, ...)` ten times with different positions/rotations expecting ten copies; only one renders (or all collapse to the same position).

**Non-obvious cause:** `FilamentInstance` is the actual scene-graph instance Filament tracks. Calling `ModelNode` multiple times with the SAME instance is interpreted as "this is the same node moved around" — only the last-declared transform wins.

**Fix:** create one `FilamentInstance` per `ModelNode` call:

```kotlin
// Wrong: only one snake will render
val snakeInstance = remember { modelLoader.createModelInstance("models/snake.glb") }
snakeTransitions.forEach { ModelNode(modelInstance = snakeInstance, ...) }

// Right: ten separate instances
val snakeInstances = remember {
  snakeTransitions.map { modelLoader.createModelInstance("models/snake.glb") }
}
snakeTransitions.forEachIndexed { i, t ->
  ModelNode(modelInstance = snakeInstances[i], ...)
}
```

### glTF models have wildly varying intrinsic sizes — use `scaleToUnits`, not raw `scale`

**Symptom:** you scale a `ModelNode` to 0.5 and the model fills the entire scene; you scale another to 0.5 and it's an invisible speck. You've been guessing scale factors by trial and error.

**Non-obvious cause:** glTF authors don't agree on unit conventions. Quaternius/Poly Pizza CC0 models often have local-space dimensions of 0.02–0.05 units (mm-scale geometry), while other models are unit-scaled or meter-scaled. The `scale = Float3(s, s, s)` parameter is a multiplier on the local geometry — meaningless without knowing the source size.

**Fix:** use the `scaleToUnits: Float` parameter on `ModelNode` instead of `scale`. It tells SceneView "make the longest dimension of this model's bounding box equal to N world units," and it works consistently regardless of source units:

```kotlin
ModelNode(
    modelInstance = pawnInstance,
    scaleToUnits = 0.85f,  // pawn's longest dimension = 0.85 world units
    position = Float3(x, y, z),
)
```

For investigating an unfamiliar `.glb`, you can read its accessor bounding boxes from the JSON chunk with a tiny Python script:

```python
import struct, json

def read_glb(path):
    with open(path, 'rb') as f:
        data = f.read()
    chunk_len = struct.unpack_from('<I', data, 12)[0]
    return json.loads(data[20:20+chunk_len].decode('utf-8'))

j = read_glb('model.glb')
pos_accs = [a for a in j.get('accessors', []) if a.get('type') == 'VEC3' and 'min' in a]
xs = [a['min'][0] for a in pos_accs] + [a['max'][0] for a in pos_accs]
ys = [a['min'][1] for a in pos_accs] + [a['max'][1] for a in pos_accs]
zs = [a['min'][2] for a in pos_accs] + [a['max'][2] for a in pos_accs]
print(f'bbox: w={max(xs)-min(xs):.3f}, h={max(ys)-min(ys):.3f}, d={max(zs)-min(zs):.3f}')
```

This is useful to confirm a model's authored axes (which dimension is "length", which is "up") before deciding rotation.

### glTF models often have auto-playing animations

**Symptom:** a snake/character model that should be static keeps wiggling its rigged body — distracting in a static board display.

**Non-obvious cause:** `ModelNode` defaults `autoAnimate = true`. If the glTF contains armature animation tracks (most Quaternius character/animal models do), they start playing on load.

**Fix:** set `autoAnimate = false` explicitly. Drive playback manually only when you want the animation to play (e.g., trigger the snake's bite animation when a player lands on its head, then idle the rest of the time).

```kotlin
ModelNode(
    modelInstance = snakeInstances[i],
    autoAnimate = false,
    scaleToUnits = 0.7f,
    ...
)
```

### `Scene` uses a `SceneScope` trailing-lambda receiver, not `childNodes`

**Symptom:** copying a SceneView snippet from a 2.x tutorial gives `No parameter with name 'childNodes' found`.

**Non-obvious cause:** SceneView changed APIs between major versions. In 4.x the scene contents are declared inside a `Scene { ... }` trailing lambda with a `SceneScope` receiver. `SceneScope` provides composable functions like `CubeNode`, `SphereNode`, `CylinderNode`, `ModelNode`, `LightNode`, `PathNode` — declared as children, not passed as a list.

**Fix:** drop the `childNodes` parameter, put node declarations inside the trailing lambda (see the basics example at the top of this doc).

The deprecation warning still surfaces in 4.17 ("Use SceneView instead") — both `Scene` and `SceneView` work for now, but watch for that migration in future versions.

### Overhead-camera world→screen axis mapping is not intuitive

**Symptom:** you set up an overhead camera with `position = Float3(0, 14, 0)` looking at origin, place a "square 1" tile at world (-4.5, 0, +4.5), and it ends up at top-right of the screen instead of bottom-left.

**Non-obvious cause:** with a perfectly overhead camera (camera position directly above target), the camera's "up" direction is ambiguous. Filament picks one based on the tiny floating-point bias in your position vs. target. Combined with the camera's handedness conventions, the resulting world-to-screen axis mapping is non-intuitive and worth treating as opaque.

**Fix:** don't reason from first principles. Establish the mapping empirically once — place a single distinct object at known world coords, screenshot, observe where it lands on screen, then derive the rules. Use a slight Z offset on the camera position to make the "up" direction deterministic across runs:

```kotlin
val cameraNode = rememberCameraNode(engine) {
  // The -0.001 z bias on position vs. target gives Filament a well-defined
  // camera "up" — without it, the up-axis is ambiguous and may flip on you.
  position = Float3(0f, 14f, -0.001f)
  lookAt(Float3(0f, 0f, 0f))
}
```

For the portal-games project the empirical mapping with that camera ended up: world +X → screen LEFT, world +Z → screen UP. Other camera configurations will differ — verify your own.

## Sourcing CC0 / CC-BY 3D models

- **Poly Pizza** (<https://poly.pizza>) — well-curated catalogue of free glTF models, license clearly shown on each model page. **Quaternius** is a reliable CC0 author (animals, vehicles, characters). Many ladder/snake/dice models available CC-BY.
- Direct .glb download URLs on Poly Pizza follow `https://static.poly.pizza/<uuid>.glb` — once you have a model page open, grep the page source for `static.poly.pizza/.*\.glb` to extract.
- **Kenney.nl** (<https://kenney.nl>) packs are CC0 but mostly 2D (PNG sprites); the 3D content is more limited. The Animal Pack and Boardgame Pack are good 2D pickups.
- Drop downloaded `.glb` files in `app/src/main/assets/models/` and load with `modelLoader.createModelInstance("models/<name>.glb")`.

## Performance notes

- Filament native libs add ~5–10 MB to APK size. The "Unable to strip the following libraries" warning during build is expected (`libfilament-jni.so`, `libgltfio-jni.so`, etc.).
- Each ModelNode (especially with glTF + autoAnimate) costs draw calls and CPU time for skinning. The portal-games 3D scene renders ~100 board tiles + ~10 snakes + ~11 ladders + 2 pawn models + 1 dice + lights smoothly on Portal+. Going much beyond that may need profiling.
- Use the hzdb Perfetto trace tools (`mcp__hzdb__capture_perfetto_trace` etc.) to profile if you see frame drops.

## Reference: working code

The `3d-rewrite` branch of `~/code/portal/games` has a complete working 3D Snakes & Ladders scene: 10×10 board (procedural CubeNode tiles), procedural ladders (CylinderNode rails + rungs stretching FROM→TO), procedural snake bodies (chain of tapering SphereNodes) with glTF heads (autoAnimate=false), animated dice cube with face dots, overhead camera, 2 directional lights, full game-state machine wired to the 3D nodes. See `app/src/main/java/com/example/portalgames/games/snakes/SnakesAndLaddersScreen.kt`.
