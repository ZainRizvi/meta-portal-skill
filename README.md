# meta-portal-skill

A Claude Code plugin for building Android apps that target [Meta Portal](https://developers.meta.com/horizon/documentation/android-apps/portal-development/) devices (touch + TV).

Ships one skill:

- **`portal-device`** — auto-triggers on Portal-related work (or invoke with `/portal-device`). Walks Claude through SDK setup, the build/sideload loop, Portal-specific design constraints, and the `hzdb` MCP tool surface. Grows over time with hard-won lessons from real Portal projects.

## Install

```bash
# Add as a marketplace, then install the plugin
claude plugin marketplace add https://github.com/ZainRizvi/meta-portal-skill
claude plugin install meta-portal-skill@meta-portal-skill
```

## What's in here

```
skills/portal-device/
  SKILL.md          # Main entry point. Read this first.
  docs/             # Bite-size reference docs the skill can point at.
    sdk-setup.md
    sideload.md
    material3-icons.md
    hzdb-mcp.md
    3d-modeling.md  # SceneView/Filament/glTF gotchas. Read before any 3D work on Portal.
    NOTES.md        # Open questions / unresolved oddities.
```

## Canonical example app

The [`portal-samples`](https://github.com/meta-quest/portal-samples) repo is the reference template. The skill points there for project layout, Gradle config, manifest entries, and idiomatic Compose usage on Portal hardware.

## License

MIT — see [LICENSE](LICENSE).
