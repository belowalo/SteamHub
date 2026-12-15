SteamHub 0.1.7 includes a UI overhaul, smaller improvements and independent signed runtime (DLL) updates.

After this one-time app update, SteamHub can receive reviewed runtime packages without a new full app release. Packages must match the exact Steam build and supported runtime interface. Signatures, hashes, DLL architecture, hook patterns and IPC metadata are checked before installation. Steam must close before files are replaced.

The updater preserves originals, recovers interrupted installation or rollback, rejects older releases and conflicting files, and holds a rolled-back release so it is not reapplied automatically. Settings > Steam integration > Runtime updates and rollback shows the saved file changes and asks for confirmation. Lua files, custom configuration and provider keys are retained.

Also includes the previously local improvements: automatic launch-process evidence and exit codes, build/depot details with an optional review guard, game-fix build-change warnings, confirmed fix undo previews, and existing-Lua import checks. The review guard applies to launches through SteamHub and does not freeze Steam updates. Process evidence does not guarantee gameplay or multiplayer compatibility.

New runtime code still requires a compatible upstream build and maintainer review; an incompatible runtime interface can still require an app update. This updater does not resolve game ownership-ticket denials. Application source remains private; dependency notices and corresponding upstream sources accompany distributions.
