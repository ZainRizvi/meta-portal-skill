# Notes — open questions and unresolved oddities

Use this file to park observations that aren't yet a confirmed "lesson" — things you noticed once but haven't reproduced or fully diagnosed. Promote them into `SKILL.md`'s Hard-won lessons section (or their own `docs/*.md`) once you understand the cause and the fix.

## Open

- `adb shell input tap <x> <y>` on a Portal sometimes doesn't register a Compose `IconButton` hit, even when the coords appear inside the button's visual bounds. Not yet root-caused. Workaround: physical tap on the device.
