# How It Works

## When it runs

Threshold runs at the **first login after each boot**. Logging out and back in, locking/unlocking and fast user switching don't count. Users in `ignoredUsers` never trigger it.

```
boot ─► daemon starts, reads profile
          │
login ─► reads profile again (this copy decides)
          │
          ├─ nothing behind? ─► record "OK", no UI, done
          │
          └─ something behind ─► safety checks ─► blur ─► install items in order ─► verify ─► release
                                                                                     │
                                                                  jamf recon (background, if anything installed)
```

If `minimumOSVersion` is set and the Mac's macOS is older, Threshold stops right after reading the profile: no blur, no installs, `overall` is `OS BELOW MINIMUM`. The check runs again at the next boot, so the first login after an OS upgrade goes ahead.

The profile is read at boot and again at login. If the boot copy has no items (MDM may not have delivered the profile that early), Threshold waits and decides from the login copy.

## For each item

1. **Read the installed version** from the app's `Info.plist` (`appPath`) or from `versionCommand`.
   **Not installed → skipped ("not installed")**, unless the item has `installIfMissing`: then it's installed like any out-of-date app (new builds). Unreadable version → skipped.
2. **Compare with `targetVersion`.** Dotted-numeric: `5.10` is newer than `5.9`. Already at or above target → up to date, skip.
3. **Plan.** Skipped here, before any blur, if: the item is quarantined, a hook isn't trusted, or a cached package is unusable (unless it has a `fallbackTrigger`, then it becomes a Jamf policy item).
4. **Install.** Run the pre-hook, then the Jamf trigger or `installer -pkg`.
5. **Verify.** Read the version again. Still below target = failed.
6. **Health check** (if any `health*` key is set): process running, command exits 0, or URL reachable.
7. **Post-hook.**

Items run one at a time, in profile order.

## Safety checks

Checked before anything is installed:

| Check | Effect if it fails |
|---|---|
| swiftDialog present, trusted, ≥ 2.5.0 | Nothing runs. `BLOCKED` |
| Battery ≥ `minBatteryPercent` (or on AC if `requireAC`) | All items skipped |
| Free disk ≥ `minFreeDiskGB` | All items skipped |
| `jamf` binary trusted | Jamf items skipped |
| Jamf Pro server reachable | See *Network wait* |

Safety skips never count toward quarantine. If everything due is skipped, no blur is shown.

## Network wait

Wi-Fi often joins a few seconds **after** login, so the Jamf Pro server can look unreachable at first.

If it's unreachable and `networkWaitSeconds` > 0 (default 30):

- The blur goes up anyway; cached-package items install first if they come first.
- At the first Jamf item, the row shows **"Waiting for network"** and Threshold rechecks about every 5 s.
- Server comes back → items run normally.
- Wait runs out → Jamf items are skipped ("Jamf Pro server unreachable"), retried next login. Not counted toward quarantine.

The wait happens once per run and counts against `capSeconds`. With `networkWaitSeconds` = 0, Jamf items are skipped immediately, and if nothing else is due there's no blur at all.

## Cached package vs Jamf policy

| | `cachedPackage` | `jamfTrigger` |
|---|---|---|
| Needs network at login | No | Yes |
| Speed | Fast (local) | Download + policy overhead |
| You maintain | sha256 + package on disk (e.g. pre-cached by Jamf to the Waiting Room) | A Jamf policy with a custom event |
| Best for | VPN / ZTNA / network clients | Everything else |

Use both: a cached package with a `fallbackTrigger`. If the package is missing, damaged, wrong hash, wrong signer or in an untrusted folder, Threshold runs the Jamf trigger instead (never the bad package). The result says `cached package missing; used fallback trigger` (or the actual problem).

## The cap rule

The blur lifts at `capSeconds` (default 300). No exceptions. At the cap:

- **Not started yet** → skipped, retried next login.
- **Waiting/downloading in Jamf** → cancelled, retried next login. Counts toward quarantine.
- **Installing** → **never killed.** The blur lifts, the install keeps going, and a small window tells the user the app is still updating and not to restart. Result: `STILL RUNNING`.

How Threshold tells *waiting* from *installing* in a Jamf policy: while `jamf policy` has no child processes, or only `curl`, `jamfAgent`, `sleep`, `logger`, `jamfHelper`, it's waiting. As soon as anything else appears under it (`installer`, a script, `ditto`, `softwareupdate`, …) it's installing, for good. When unsure, it assumes installing.

The window has its own timer too (`capSeconds` + 60 s), so the blur lifts even if the daemon crashes.

## Quarantine

An item that fails `maxConsecutiveFailures` times in a row (default 3) **for the same target version** is skipped until you change its `targetVersion`. That stops a broken item from blurring every login.

Counts: pre-install hook failed, version unchanged after install after install (including a Jamf policy that's not scoped to this Mac), health check failed, still installing at the cap, Jamf policy cancelled at the cap.

Doesn't count: safety skips, Jamf unreachable, not started because of the cap, failing post-hook after a good version check, unusable cached package, hook found untrusted while planning.

There is no separate "install failed" check: Threshold judges an install only by the version on disk afterwards.

## What the user sees

A blurred full-screen swiftDialog window with your `title`, `message` and `icon`, and one row per item:

| Row status | Meaning |
|---|---|
| Waiting for network | Waiting for the Jamf Pro server |
| Waiting | Jamf policy started, nothing installing yet |
| Installing | Installer running |
| Pending | Not started yet |
| Verifying | Checking the version |
| Checking | Running the health check |
| Done / Failed / Skipped | Final (Failed and Skipped show the reason) |
| Still installing | Installer still running at the cap |

On failure, `supportText` is shown.

Users can't close the window: there's no close button, and keyboard shortcuts (Cmd+Q, Cmd+W, ...) don't work. If you set `quitKey`, **Cmd + that key** closes it (for admins and help desk); updates already installing continue in the background.
