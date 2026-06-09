# Synaptodeck Releases

Public mirror for Synaptodeck installer downloads + auto-updater manifest.

## Where the app lives

- **Source code:** [github.com/synaptodeck/synaptodeck](https://github.com/synaptodeck/synaptodeck) (private)
- **Download:** [Latest release](https://github.com/synaptodeck/synaptodeck-releases/releases/latest)
- **Marketing site:** https://synaptodeck.app (coming soon)

## What's in each release

Every tagged release here contains the installer + auto-updater artifacts that the in-app updater pulls from `latest.json`. Three platforms per release:

- **Windows x64**: `Synaptodeck_<version>_x64_en-US.msi` (recommended) and `Synaptodeck_<version>_x64-setup.exe`
- **macOS Apple Silicon**: `Synaptodeck_<version>_aarch64.dmg`
- **macOS Intel**: `Synaptodeck_<version>_x64.dmg`

Each `.msi` / `.dmg` is paired with a `.sig` file (minisign signature) that the auto-updater verifies before installing.

## Migrating from AppDeck

This product was previously called **AppDeck**. As of v0.88.0 it's **Synaptodeck**. Your existing AppDeck install will migrate all decks, buttons, audit history, and saved credentials automatically on first launch — no manual data export needed.

If you're on AppDeck v0.87.x, the auto-updater in your install points at the legacy mirror (`rozos1979/appdeck-releases`), which won't receive v0.88.0 builds. **One-time manual download required** — grab the v0.88.0 installer from the latest release above. From v0.88.1 onward, auto-updates work normally from this mirror.

## Reporting issues

User reports go to: [github.com/synaptodeck/synaptodeck-feedback](https://github.com/synaptodeck/synaptodeck-feedback) (via the in-app 📮 Report a Problem flow in Settings → Help & Support).
