# portss

macOS menu bar app that lists development ports per project group. SwiftPM: `PortssCore` (models, storage, no UI) and `portss` (AppKit app).

- Test: `swift test` · Debug build: `swift build`
- `./scripts/build-app.sh` builds the release app and also installs it over `/Applications/portss.app`. It needs `Assets/AppIcon.icns`.
- The app icon is generated from `PortGlyph`: change the glyph, then run `./scripts/generate-app-icon.sh`.

## Gotchas

- Keep it pure AppKit (`NSStatusItem` + `NSMenu`) with no dependencies. The point of the app is its small footprint (about 4-7 MB RAM, 220 KB binary).
- User data is `~/Library/Application Support/portss/ports.json`. Tests and experiments must not write there.
- `GroupMenuItemView` and `PortMenuItemView` share a 14 pt inset so grouped and standalone rows line up whatever the menu's state column does. Change both together.
- Launch at login writes `~/Library/LaunchAgents/com.local.portss.plist`, which points to `/Applications/portss.app`, not to a debug build.
- The standard Edit menu exists only so Cmd+A/C/V/X/Z work in Manage Ports text cells.
- Adding, editing and deleting happen only in the Manage Ports window. The status menu is for copying and settings.
- Validation errors show in the Manage Ports status line; storage errors raise an alert.
