# Security policy

## Supported versions

Security fixes target the latest published stable Windows x64 release. Update to that release before reproducing a report. Older versions do not receive separate security backports.

## Report a vulnerability privately

Use [Report a vulnerability](https://github.com/belowalo/SteamHub/security/advisories/new). This private reporting channel covers SteamHub, its installer, release/update pipeline and bundled runtime integration. Do not open a public issue containing an unpatched vulnerability or proof of concept.

Include the SteamHub version, Windows version, affected component, impact, minimal reproduction and any relevant redacted logs. Include Steam's build ID when relevant. Never attach API keys, login cookies, account credentials, private signing keys or a complete app-data folder. Redact usernames and personal paths from screenshots and diagnostics.

Reports are reviewed by the maintainer, who will coordinate a fix and disclosure with the reporter. Do not publish sensitive details while that coordination is in progress. Use the normal issue forms for download/provider outages or ordinary bugs that do not expose a security vulnerability.

## Scope and trust boundaries

- SteamHub application code, filesystem operations, credential handling, installers and update verification are in scope.
- Third-party provider accounts and services, Steam itself, game executables and externally downloaded fix archives are maintained by their respective authors. Report those issues to the responsible project as well when appropriate.
- Test with accounts and files you control. Do not access someone else's data or disrupt external services to demonstrate an issue.

## Downloads and credentials

Use releases from [belowalo/SteamHub](https://github.com/belowalo/SteamHub/releases/latest). The application updater verifies a signature against its embedded public key. Updater signing is separate from Windows Authenticode code signing; Windows may still display an unknown-publisher warning. A checksum alone does not authenticate a download if its source is compromised.

Provider credentials belong in SteamHub's private settings and Windows Credential Manager. Release archives must not include personal profiles, credential exports or signing keys. Review diagnostics before sharing them.

Installing a third-party game fix can place executable code in a game folder. File-integrity checks establish that bytes match the selected package, not that the package is trustworthy or malware-free. Community policies, automated scans and signatures do not guarantee that every component is secure.
