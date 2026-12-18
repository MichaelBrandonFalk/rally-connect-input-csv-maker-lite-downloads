# Rally Connect Input CSV Maker Lite Downloads

Independent public GitHub Pages site for Lite V1.3 on macOS, Windows, and Linux Mint.

https://michaelbrandonfalk.github.io/rally-connect-input-csv-maker-lite-downloads/

Publishes macOS Apple Silicon ZIP, Windows x64 ZIP, Linux Mint DEB and portable TAR.GZ,
and the readable mapping XLSX. No private source files or databases are included.

The original application's website is not modified by this repository.
Updated December 18, 2026. Mapping guide V1.3 describes all current platform releases.

V1.3 fixes season-prefixed WhatsOn episode numbers at episode 100 and above.
The supplied 146-row case now has 146 Smart Sheet matches (previously 101),
146 Avails matches, and zero warnings (previously 225). Output through episode 99
is unchanged. All 112 automated tests pass. All historical downloads remain unchanged.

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
DEB Package remains `rally-connect-input-csv-maker-lite`. Current package version is `1.3.0`.
`app-version.json` is beside each executable: Mac `Contents/MacOS/`, Windows/Linux
portable `app/`, installed DEB `/opt/rally-connect-input-csv-maker-lite/`.

Sweet Suite's own catalog/reader is maintained separately.

V1.3 verification: 112 tests passed on macOS and native Windows/Linux CI. The Mac
ARM64 ZIP passed signature, plist, sidecar, extraction and runtime checks and was
launched locally. Windows x64 passed PE ProductVersion, sidecar, runtime and GUI
smoke checks. Linux x64 passed portable ELF, DEB Package/Version, extracted-install
sidecar, runtime and GUI smoke checks on Ubuntu 22.04 targeting Mint 21+.
The release manifest lists V1.3.0 on every platform and is generated only after
all four final public downloads match their local SHA-256 hashes.

V1.2 verification: 107 tests on macOS and native Windows/Linux CI. Mac ARM64 ZIP
extraction, plist, sidecar, code signature and runtime smoke checks passed. Windows
x64 PE ProductVersion, sidecar and GUI smoke checks passed. Linux x64 portable ELF,
DEB Package/Version, extracted-install sidecar and GUI smoke checks passed on Ubuntu
22.04 CI targeting Mint 21+. All four live final files were hashed in full and matched
the local release artifacts before the manifest was published. Prior downloads are preserved.
