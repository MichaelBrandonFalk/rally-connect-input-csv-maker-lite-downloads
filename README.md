# Rally Connect Input CSV Maker Lite Downloads

Independent public GitHub Pages site for Lite V1.2.

https://michaelbrandonfalk.github.io/rally-connect-input-csv-maker-lite-downloads/

Publishes macOS Apple Silicon ZIP, Windows x64 ZIP, Linux Mint DEB and portable TAR.GZ,
and the readable mapping XLSX. No private source files or databases are included.

The original application's website is not modified by this repository.
Updated December 10, 2026. Mapping guide V1.0 applies to Lite V1.2.

## Sweet Suite

appId: `rally-connect-input-csv-maker-lite-downloads`

Manifest: https://michaelbrandonfalk.github.io/rally-connect-input-csv-maker-lite-downloads/sweet-suite-release.json

Only Lite packages are listed, excluding the main app and mapping spreadsheets.
Each record has its own canonical version, actual architecture, direct HTTPS URL,
format, and SHA-256 of the exact published bytes. Versions derive from the Lite
app repository's `VERSION` file. Its `scripts/generate_sweet_suite_manifest.py`
checks all live final files against local byte hashes before writing this manifest.
Publish packages first, then the verified manifest. Never relabel or replace old files.

Mac bundle ID remains `com.michaelbrandonfalk.rally-connect-input-csv-maker-lite.v1-1`;
legacy display name is `Rally Connect Input CSV Maker Lite V1.1` (local V1.0 used `.v1-0`).
Windows is portable: `rally-connect-input-csv-maker-lite.exe`, ProductName
`Rally Connect Input CSV Maker Lite`; no installer/uninstall registry identity exists.
DEB Package remains `rally-connect-input-csv-maker-lite`. V1.2 package version is `1.2.0`.
`app-version.json` is beside each executable: Mac `Contents/MacOS/`, Windows/Linux
portable `app/`, installed DEB `/opt/rally-connect-input-csv-maker-lite/`.

Sweet Suite's own catalog/reader is maintained separately.

V1.2 verification: 107 tests on macOS and native Windows/Linux CI. Mac ARM64 ZIP
extraction, plist, sidecar, code signature and runtime smoke checks passed. Windows
x64 PE ProductVersion, sidecar and GUI smoke checks passed. Linux x64 portable ELF,
DEB Package/Version, extracted-install sidecar and GUI smoke checks passed on Ubuntu
22.04 CI targeting Mint 21+. All four live final files were hashed in full and matched
the local release artifacts before the manifest was published. Prior downloads are preserved.
