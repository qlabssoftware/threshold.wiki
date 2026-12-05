# Troubleshooting

Start with `results.json` (see [[Results and Monitoring]]) and `threshold check`.

## Nothing happened at login

| Check | Why |
|---|---|
| Was it the first login since boot? | Log out/in doesn't count. Restart. |
| Is the user in `ignoredUsers`? | Ignored. |
| `threshold check` → `upToDate` lists the item | Already at or above `targetVersion`. |
| `threshold check` → `skipped: not installed` | The app isn't on the Mac. Turn on **Install if missing** for that item to install it on new builds. |
| `overall` is `BLOCKED` | See below. |
| `overall` is `SKIPPED: ...` | Those apps weren't installed this run (dropped before the window, or not started during it); the reason is in parentheses (see the table below). Add a `fallbackTrigger` to cached-package apps so a missing package becomes a Jamf install. |
| `overall` is `DISABLED` | `enabled` is `false`. |
| `overall` is `OS BELOW MINIMUM` | The Mac's macOS is older than `minimumOSVersion`. Expected until it upgrades. |
| `overall` is `CONFIG ERROR` | Fix the key it names. |
| `threshold check` → `testMode: true` | The test marker is present. Remove it. |
| Profile not on the Mac | `sudo profiles show -type configuration`, look for `com.qlabs.threshold`. |

## Item skip and failure reasons

| Reason | Fix |
|---|---|
| `not installed` | The app isn't on the Mac and **Install if missing** is off for that item. |
| `version unreadable: ...` | Wrong `appPath`/`versionKey`, or the `versionCommand` failed. Test with `sudo sh -c '<command>'`. |
| `quarantined` | Failed 3 times for this target. Fix the cause, then bump `targetVersion` (or reset, see below). |
| `version unchanged (...)` | The installer ran but the version didn't change. Common: Jamf policy not scoped to this Mac, wrong package, `targetVersion` higher than the package delivers, `versionKey` reading the wrong field. |
| `cached package missing` | No file at `packagePath`. Did the cache policy run? Add a `fallbackTrigger`. |
| `cached package checksum mismatch` | `sha256` doesn't match the file. Recompute it on the cached file, see [[Package Values]]. |
| `cached package signature invalid` / `team ID mismatch` | Package unsigned, or signed by someone else. Check with `pkgutil --check-signature`. |
| `cached package in untrusted location` | A folder in the path isn't root-owned or is writable by others. Use the Jamf Waiting Room. |
| `hook not trusted` | Hook script or a parent folder isn't root-owned / is writable. See [[Security and Trust]]. |
| `pre-install hook failed` / `post-install hook failed` | The script exited non-zero. Run it with `sudo` to see why. |
| `health check failed: ...` | Installed, but the process wasn't running, the command failed or the URL didn't respond. |
| `health not checked (cap)` | Installed fine; the cap was reached before the health check. |
| `Jamf Pro server unreachable` | No network within `networkWaitSeconds`. Retried next login. |
| `jamf binary missing or untrusted` | See the trust rules for jamf. |
| `battery below N%` / `not on AC power` / `less than N GB free disk` | Safety skip, retried next login. |
| `not started (cap)` | Earlier items used up `capSeconds`. Raise it or reorder. |
| `cancelled at cap` | A Jamf policy was still downloading at the cap. Slow network or big package; consider a cached package. |
| `invalid config: ...` | That item's keys are wrong. The message says which. |

## BLOCKED: swiftDialog ...

The message says which check failed:

| Message | Meaning and fix |
|---|---|
| `swiftDialog missing or untrusted` | Not installed, or a file or folder in its path isn't root-owned / is writable by others. Threshold runs swiftDialog as root, so it refuses anything a user could have replaced. Check `ls -ld /usr/local /usr/local/bin` and `ls -l /usr/local/bin/dialog`. If `/usr/local/bin` is user-owned (common after Migration Assistant or Homebrew on Intel), Threshold falls back to the binary inside `/Library/Application Support/Dialog/Dialog.app`. Reinstalling swiftDialog's official package fixes that copy. |
| `swiftDialog version check failed (timed out after 60s)` | `dialog --version` didn't answer, twice. The Mac was very busy at login. Retried next login. If it repeats, run `time /usr/local/bin/dialog --version` on that Mac. |
| `swiftDialog version check failed (exited N: ...)` | `dialog --version` returned an error. The output after the colon is what it printed. Reinstall swiftDialog. |
| `swiftDialog X older than 2.5.0` | Update swiftDialog. |

Before 1.0.1, all of these showed as `swiftDialog missing, too old or untrusted`, and the version check gave up after 10 seconds.

## STILL RUNNING

An installer was still running when the blur lifted. Threshold never kills an installer. The user saw a small "still updating, don't restart" window. If it repeats, look at the installer: something in it is hanging (a postinstall waiting on user input, a stuck download inside a script). Being still running at the cap counts toward quarantine.

## The blur stayed up a long time

It can't stay up longer than `capSeconds` (plus a few seconds). If 5 minutes feels long, lower `capSeconds` or move slow items to cached packages. Network wait counts against the cap.

## Reset an item's failure count

Quarantine is tied to the exact `targetVersion` string, so either:

- **Fleet-wide:** change `targetVersion` in the profile. Even `5.1` → `5.1.0` counts as a new target and resets every Mac's count for that item.
- **One Mac:** `sudo rm "/Library/Application Support/Threshold/state.json"`, then restart. This clears all failure counts on that Mac.

## Something else

Collect `results.json`, the output of `threshold check`, and `log show --predicate 'subsystem == "com.qlabs.threshold"' --last 1d --info`.

## An install hangs behind the blur

A policy or script that opens a window and waits for a click (for example `xcode-select --install`) waits forever behind the blur. On a test Mac, set **Blur the screen** off, restart and log in: you'll see the window. Use a silent install method instead (a package, or `installer -pkg`). Set **Status log** to `/var/log/install.log` to watch progress under the app while it installs.

To get out from behind the blur while testing, set `quitKey` (e.g. `k`) and press **Cmd+K**, or run `sudo pkill -f "/Library/Application Support/Threshold/run/"` over SSH. The blur lifts on its own at `capSeconds` anyway.
