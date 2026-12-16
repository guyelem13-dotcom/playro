# PlayRO – fixed 1000x rates

This source tree has been modified so all EXP and item-drop rates are fixed at 1000x.

## Changes

- On server startup, all ten rate categories (base/job/quest EXP and common/heal/use/equip/card/MVP/treasure drops) are set to rAthena's value `100000` (1000x; rates are stored in hundredths, where `100` is 1x).
- Previously saved rate overrides are cleared on startup so an old save/database cannot restore a lower value.
- Server rule metadata exposes each rate as min=max=100000, making it read-only in the in-game Rules window.
- Attempts to change a rate through the server rule callback are ignored.
- The client rate-step tests and comments were updated for the fixed value.

## Android APK build

The repository's documented Android build expects macOS on Apple silicon, the Android SDK/NDK, JDK 21, Rust 1.97.1 and `cargo-ndk`. Run `android/build.sh` on a configured supported build machine. The APK also does not contain Ragnarok game data; provide your own game files separately as described in `BUILDING.md` and `data/README.md`.
