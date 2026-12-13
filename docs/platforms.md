# ESADesignKit: Platform support

**Repository type:** Reusable UI or resource package.

The Swift package declares a compatibility floor. Host app builds and UI validation are separate.

## Build settings observed in source

These are values found in checked-in configurations, not a release matrix. They can differ by target/configuration. Use the actual build settings for the app, extension, package or test under change.

- [Package.swift](../Package.swift): `.iOS(.v18)`, `.macOS(.v14)`, `.watchOS(.v11)` (package minimums, not an app-distribution claim).

## Source of truth

- [Package.swift](../Package.swift)
- [README.md](../README.md)

Do not raise or lower minimum versions, add device families, or imply shipping support as part of a documentation-only change. Gate newer APIs by availability when needed and test a fallback on the oldest supported destination. Only mark an integration supported after checking the relevant target and runtime.
