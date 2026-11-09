# Security and Trust

Threshold runs as root. The rule: **everything it runs as root must be something only root could have put there.** If it can't prove that, it skips the item rather than run it.

The blur is a strong deterrent, not a security boundary. Don't rely on it to keep a determined user off the desktop.

## Configuration

Only managed preferences (delivered by MDM to `/Library/Managed Preferences`) are read. A `defaults write com.qlabs.threshold ...` by a user or admin has no effect.

## Cached packages

All of these must hold, or the package is not used (skipped, or replaced by `fallbackTrigger`):

- Every folder in its path is root-owned and not writable by group/others (the Jamf Waiting Room qualifies: `/Library/Application Support/JAMF/Waiting Room/`).
- The file matches `sha256`.
- It's signed by `teamID`.
- It's checked and installed at its real (canonical) path, so a symlink can't swap the file between the check and the install.

Threshold never deletes or moves cached packages.

## Hook scripts

- Regular file (not a symlink), root-owned, not writable by group/others.
- Same for every parent folder up to `/`.
- Run as root via the checked path, 120 s limit.

An untrusted hook makes the item skip at planning time, so it never triggers the blur.

Good: `/Library/Management/threshold/quit-zoom.sh`, root:wheel, 755, deployed by a package.
Bad: anything under `/Users`, `/tmp`, `/usr/local` on a Homebrew Mac, or a folder your package created with 777.

## swiftDialog and jamf

| Binary | Tried in order |
|---|---|
| swiftDialog | `/usr/local/bin/dialog`, `/Library/Application Support/Dialog/Dialog.app/Contents/MacOS/dialogcli`, `…/MacOS/Dialog` |
| jamf | `/usr/local/bin/jamf`, `/usr/local/jamf/bin/jamf` |

Each is resolved to its real file, which must pass the hook-script rule; any symlink on the way must sit in a root-owned, non-writable folder chain. The first candidate that passes is used, and Threshold runs the resolved file, never the symlink.

- No trusted swiftDialog → nothing runs, `BLOCKED`.
- No trusted jamf → `jamfTrigger` items skipped, no `jamf recon`.

Check a Mac: `ls -ld /usr/local /usr/local/bin` and `ls -l /usr/local/bin/dialog /usr/local/bin/jamf`.

## Commands in the profile

`versionCommand` and `healthCommand` run as root through `/bin/sh -c`. They come from the managed profile, so whoever can edit the profile can run commands as root on every scoped Mac. Treat profile edit rights in your MDM like root access.

## Test markers

Two files switch on test-only behavior. **They must never exist on a production Mac.**

| File in `/Library/Application Support/Threshold/` | Effect |
|---|---|
| `THRESHOLD_TEST_MODE` | Config is read from `test-config.plist` instead of the profile. |
| `THRESHOLD_ALLOW_UNSIGNED` | Items with `teamID` `UNSIGNED00` skip the signature check. |

Both are ignored unless root-owned and not writable by others. Test mode is loud: error-level log on every run, `testMode: true` in results, and the EA reports `TEST MODE: ...`. Make a smart group for it.
