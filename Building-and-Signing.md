# Building and Signing

Source: [qlabssoftware/threshold](https://github.com/qlabssoftware/threshold). Swift package targets `ThresholdCore` (logic, fully unit-tested) and `threshold` (the binary).

Requires macOS 14+, Xcode with Swift 6 toolchain, Apple silicon.

## Run the tests

```sh
swift test
```

## Build the package

```sh
Scripts/build-pkg.sh
# → build/Threshold-<version>.pkg (unsigned; version from `threshold version`)
```

Set `VERSION` for a release number:

```sh
VERSION=1.0.0 Scripts/build-pkg.sh
```

## Sign and notarize

| Variable | Value |
|---|---|
| `SIGN_IDENTITY` | Developer ID **Application** certificate (name or SHA-1). Signs the binary with hardened runtime. |
| `INSTALLER_IDENTITY` | Developer ID **Installer** certificate. Signs the pkg. |
| `NOTARY_PROFILE` | `notarytool` keychain profile. Submits, waits and staples. |

```sh
VERSION=1.0.0 \
SIGN_IDENTITY="Developer ID Application: Your Company (TEAMID1234)" \
INSTALLER_IDENTITY="Developer ID Installer: Your Company (TEAMID1234)" \
NOTARY_PROFILE=notary \
Scripts/build-pkg.sh
```

Create the notary profile once:

```sh
xcrun notarytool store-credentials notary --apple-id <apple-id> --team-id TEAMID1234
```

If several certificates share a name (e.g. an older pair still in the keychain), pass the SHA-1 instead: `security find-identity -v -p codesigning`.

## Verify

```sh
pkgutil --check-signature build/Threshold-1.0.0.pkg
spctl -a -vv -t install build/Threshold-1.0.0.pkg     # accepted, source=Notarized Developer ID
xcrun stapler validate build/Threshold-1.0.0.pkg
shasum -a 256 build/Threshold-1.0.0.pkg
```

## What's in the package

| Path | |
|---|---|
| `/Library/Application Support/Threshold/threshold` | Binary |
| `/Library/LaunchDaemons/com.qlabs.threshold.plist` | LaunchDaemon (loaded by `postinstall`) |

It's a component package: fine for Jamf policies and `installer -pkg`. For MDM `InstallEnterpriseApplication`, wrap it with `productbuild --package ...` and sign that.

## Other files in `Packaging/`

| File | |
|---|---|
| `com.qlabs.threshold.schema.json` | Jamf custom schema |
| `example.mobileconfig` | Example profile (placeholders) |
| `threshold-ea.sh` | Jamf extension attribute |
| `uninstall.sh` | Uninstaller |
