# hzdb MCP — practical usage

`hzdb` is Meta's Horizon OS / Portal development MCP server. It exposes Portal-specific tools that you wouldn't get from generic Android tooling.

## Install at the project level

From inside the project root:

```bash
npx -y @meta-quest/hzdb mcp install project --dotfile true -y
```

That writes `.mcp.json` at the project root with the `hzdb` server entry. Commit the file so the whole team and CI pick it up.

After install, restart your AI tool so the server is loaded.

## Default command type

The installer picks `bunx` by default, which requires `bun` to be installed. To force `npx` instead:

```bash
npx -y @meta-quest/hzdb mcp install project --dotfile true --command-type npx --force -y
```

## The tools you'll use most

### `take_screenshot`

```
mcp__hzdb__take_screenshot(method: "screencap")
```

Reliable Android screencap path. Returns the image directly in the conversation. **Use this after every install** to verify a UI change really rendered. The default `metacam` method sometimes fails on locked or recently-woken Portals; `screencap` is more robust.

### `get_device_logcat`

Pull recent logcat lines. First reach when an app crashes after install, or when behavior diverges from expectation.

### `meta_docs_search` + `meta_docs_get_page`

Search Meta's developer docs, then fetch the full page. Prefer this over guessing API names from memory — the docs are authoritative and the search is fast.

### `search_api_reference` + `get_api_details`

Horizon OS API lookup. Use when reaching for an unfamiliar SDK class or method.

### `capture_perfetto_trace` + `load_trace_for_analysis` + `analyze_trace`

Performance work. Capture a Perfetto trace while reproducing jank or slow startup, load it, then ask for analysis. The `analyze_trace` tool surfaces hot threads, frame drops, and GC pauses.

### `take_screenshot` + `get_device_logcat` is the standard debug pair

Whenever a build "succeeds but doesn't work right," the loop is:

1. `mcp__hzdb__take_screenshot` — see what's actually on screen.
2. `mcp__hzdb__get_device_logcat` — see what the app said about it.

Together they usually pinpoint the issue in one pass.

## When hzdb tools are NOT available

The `hzdb` MCP server only loads tools after the AI tool is restarted post-install. If you just ran the installer and `mcp__hzdb__*` tools aren't in the schema, the user needs to restart their session (Claude Code, Cursor, etc.) once.

If the user's environment can't run MCP servers (some sandboxed CI setups), fall back to raw `adb` for screenshots:

```bash
adb shell screencap -p > /tmp/screen.png
```

…then read the file. Not as smooth, but it works.
