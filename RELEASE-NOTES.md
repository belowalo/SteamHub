SteamHub 0.1.11 updates vulnerable dependencies and hardens the release process.

Updates ZIP archive handling to 9.10.0, SQLite through rusqlite 0.41.1/libsqlite3-sys 0.39.1, and patched JSON, cookie and URL libraries. ZIP filename validation errors now stop imports, and database file sizes use checked conversions. Existing profiles and stored data formats are retained.

Updates Vite, Vitest, jsdom and affected npm transitive dependencies. npm and both Rust dependency audits report zero vulnerabilities. A GTK warning remains visible for the unsupported Linux backend; GTK is not included in the Windows x64 dependency graph.

Release builds now install exact locked npm dependencies without install hooks, audit them, refresh license notices, and keep signing credentials out of installation/test process environments. Native tests run sequentially to respect the runtime installer lock.
