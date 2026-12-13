# ESADesignKit: Validation guide

## First checks

Verify semantics, Dynamic Type, keyboard/focus and contrast in a representative host on each declared platform.

- Run `swift test` for declared package tests on a compatible toolchain; this does not verify an app target.

## Record results

For app or host changes, record the commit, toolchain, scheme/configuration, OS/device, the path tested and whether it passed. Test a representative permission/denial or offline path when the change crosses that boundary. Consider compact width, resizing, VoiceOver, keyboard and localization as appropriate to the surface. Mark simulator-only, unsigned and synthetic checks separately; do not report real hardware, paid transactions or production services as verified unless tested.
