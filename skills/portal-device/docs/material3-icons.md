# Material 3 + Compose: the icons gotcha

## Symptom

```
e: MainActivity.kt:16:34 Unresolved reference 'icons'.
e: MainActivity.kt:64:29 Unresolved reference 'Icons'.
```

…when you try to use `Icons.Filled.ArrowBack`, `Icons.Filled.Science`, `Icons.Default.Menu`, or any other named icon.

## Cause

`androidx.compose.material3:material3` ships only the bare minimum — no `androidx.compose.material.icons.*` types are on the classpath. Those live in a separate dependency, `material-icons-extended` (or, for just the most common ones, `material-icons-core`).

Many Compose samples online assume both are present. They aren't, by default, in a clean Portal-samples-style project.

## Fix A — add the icons dependency

In `gradle/libs.versions.toml`:

```toml
androidx-compose-material-icons-extended = { group = "androidx.compose.material", name = "material-icons-extended" }
```

In `app/build.gradle.kts`:

```kotlin
implementation(libs.androidx.compose.material.icons.extended)
```

The extended icon set is large (~10 MB). For a release build you'll want to either rely on R8 to strip unused icons or pull in just `material-icons-core` if you only need a handful.

## Fix B — use Unicode / emoji in `Text`

For one-off affordances (a back arrow, a beaker icon for a "playground" hatch, etc.), this is the cleanest path. No dependency, no APK bloat:

```kotlin
IconButton(onClick = onOpenPlayground) {
  Text("🧪", style = MaterialTheme.typography.titleLarge)
}

IconButton(onClick = onBack) {
  Text("‹", style = MaterialTheme.typography.headlineMedium)
}
```

Works on Portal's font stack. Use this when you only need 1–3 icons.

## Which fix to use

- **1–3 icons total** → emoji/Unicode (Fix B).
- **Anywhere icons are a UI system** (toolbar with 5+ icons, settings list, nav) → add the dependency (Fix A).
- **Production app where binary size matters** → Fix A + rely on R8 minification, or migrate to vector drawables in `res/drawable/` and load with `painterResource()`.
