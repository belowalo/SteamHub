SteamHub 0.1.8 automates runtime repair from discovery through installation.

The hourly pipeline discovers stable upstream loader/runtime releases and exact-build Steam metadata, downloads checksum-verified official Steam files, validates hook signatures and IPC methods, and tests startup with the candidate on a disposable Windows worker. Only passing candidates are signed and published, together with their sources and test evidence.

A per-user maintenance worker checks for tested runtime packages even when the app window is closed. It starts at Windows sign-in, detects Steam build changes, downloads matching signed packages and installs when Steam exits. A fatal Steam startup dialog can be closed automatically after a validated repair is ready. Startup failures after replacement trigger rollback and hold the failed release. Custom files and Lua configuration are preserved.

Includes support for Steam's chained IPC function layout, the corrected DWM loader, missing-loader recovery and adoption of identical previously installed repairs. Compatible upstream code and matching metadata must exist before a repair can pass. Gameplay and multiplayer compatibility remain game-specific.
