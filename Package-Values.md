# Package Values

A **Cached package** item needs three values from the `.pkg`: its SHA-256, its signing Team ID, and the version it installs. Use the **same `.pkg` file you uploaded to Jamf**.

## SHA-256

The SHA-256 is a fingerprint of the file. Threshold only installs the package if it matches exactly.

1. Open **Terminal**.
2. Type `shasum -a 256 ` (with a space at the end).
3. Drag the `.pkg` from Finder into the Terminal window. This pastes its path.
4. Press **Return**.

```
$ shasum -a 256 /Users/you/Downloads/GoogleChrome.pkg
3e50ac38601a0acd68f350eec777c6d2584e88e495c24104aaffd867f52a97c8  /Users/you/Downloads/GoogleChrome.pkg
```

Copy the 64 characters **before** the space. That's the value for **Package SHA-256**.

**Most reliable:** run it on a test Mac against the file Jamf actually cached. That guarantees it matches:

```sh
shasum -a 256 "/Library/Application Support/JAMF/Waiting Room/GoogleChrome.pkg"
```

> Every new package gets a new SHA-256, even the same app version downloaded again. Update it in the profile whenever you replace the package.

## Team ID

The Team ID shows who signed the package.

1. In Terminal, type `pkgutil --check-signature ` (with a space).
2. Drag the `.pkg` in and press **Return**.

```
   1. Developer ID Installer: Google LLC (EQHXZ8M8AV)
```

The 10 characters in parentheses are the **Signing Team ID**: `EQHXZ8M8AV`.

If it says `Status: no signature`, the package is unsigned and Threshold won't install it. Sign it with your own Developer ID Installer certificate and use your own Team ID.

## Target version

The version the package installs. Install the package on a test Mac, then:

```sh
defaults read "/Applications/Google Chrome.app/Contents/Info" CFBundleShortVersionString
```

Use that exact value for **Target version**. If you set it higher than what the package installs, every install will count as failed.

## Package path

The path where Jamf caches the file:

```
/Library/Application Support/JAMF/Waiting Room/<file name as uploaded to Jamf>
```

Type it exactly, including spaces and capital letters, **without quotes**. To check on a test Mac:

```sh
ls "/Library/Application Support/JAMF/Waiting Room/"
```
