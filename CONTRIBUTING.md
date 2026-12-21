# Contributing to SteamHub

Read the [code of conduct](CODE_OF_CONDUCT.md) and [security policy](SECURITY.md) first.

## Bugs and feature requests

Search existing [issues](https://github.com/belowalo/SteamHub/issues), then use the bug or feature form. Include your app version, Windows version, reproduction steps and expected result. Redact provider keys, account details and personal paths. Send vulnerabilities through the private reporting link in SECURITY.md.

## Pull requests

The public repository distributes installers, documentation and signed update feeds. Application source is maintained privately; authorized collaborators work in the private build repository. Public contributions can improve documentation, installer handling and issue reports. Discuss substantial behavior changes in an issue before implementation.

Keep changes focused and explain what changed, why and how it was verified. Preserve existing profiles and edited files. Do not disable signature checks, TLS verification, path validation or security checks to make a change pass. Never commit live credentials, personal Lua files, game files, app-data folders or generated private signing material.

For runtime/dependency updates, record upstream provenance and retain required licenses and corresponding source. Do not edit a signed compatibility payload by hand; use its established validation and signing pipeline. Do not replace files in an already published release; publish a new version.

## Authorized source development

Use the project's pinned Rust toolchain and Node version. Relevant checks include:

```text
npm ci
npm run build
npm test
cargo test --manifest-path src-tauri/Cargo.toml --locked
```

Run additional native checks for filesystem, updater or runtime changes. Explain any check that could not run. Releases use `scripts/Release-SteamHub.ps1`; see `docs/RELEASING.md` in the source repository. Signing credentials stay outside the checkout and are never part of a pull request.
