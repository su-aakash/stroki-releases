# Stroki releases

Public **macOS installers only** for [Stroki](https://stroki.ai). No application source code lives in this repository.

| Asset | Use |
|-------|-----|
| `Stroki-*-.dmg` | First install from the website |
| `Stroki-*-.zip` | Sparkle in-app updates (URL in `appcast.xml` on stroki.ai) |

Built and notarized from the private `su-aakash/Stroki` repo, then published here via `macOS/scripts/publish-stroki-public-release.sh`.

**Do not** commit secrets, source, or model weights to this repo.
