SteamHub 0.1.6 adds launch setup checks and guided compatibility repair.

Launching through SteamHub now reviews the current game folder, reviewed Lua runtime DLLs, and Steam-build compatibility metadata. Missing or unverified setup blocks the request. SteamHub rechecks blocking conditions immediately before sending the launch request to Steam.

The review shows game-specific previous Steam launch failures, changed fix files, and known launcher/DRM requirements. Warnings require confirmation. Historical failures are not predictions of the next launch; passing setup checks does not verify a Steam license or guarantee the hooks loaded.

Check compatibility repair uses the existing signed feed, preserves conflicting runtime files, and reports when Steam must close before applying metadata. Changed game fixes link to their review flow; ownership-ticket denials offer account and Steam file-verification guidance. This release does not resolve ownership-ticket denials by itself.

Direct launches from Steam do not pass through SteamHub's review. Existing profiles, provider keys, Lua configurations and game files are preserved. Source and build automation remain in the private repository; dependency notices and corresponding dependency source archives accompany the release.
