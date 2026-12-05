# Results and Monitoring

## results.json

`/Library/Application Support/Threshold/results.json`, rewritten after every run. It holds the **last run only**, not history: an app skipped this boot is retried next boot, and the file then shows that run's outcome. The one boot that doesn't rewrite it is when the user had already been logged in for more than 10 minutes (Threshold steps aside), so check `runAt` / `bootSession`. For history, use the extension attribute in Jamf inventory or the log in `/Library/Logs/Threshold`.

```json
{
  "overall" : "OK",
  "runAt" : "2026-11-08T05:24:56Z",
  "user" : "jsmith",
  "bootSession" : "4520F407-0877-4ABA-81C7-147D438054D6",
  "testMode" : false,
  "items" : [
    {
      "id" : "cisco-secure-client",
      "displayName" : "Cisco Secure Client",
      "state" : "done",
      "versionBefore" : "5.1.4.74",
      "versionAfter" : "5.1.6.103",
      "durationSeconds" : 27.2,
      "reason" : "cached package missing; used fallback trigger",
      "countsAsFailure" : false
    }
  ],
  "skipped" : [ { "id" : "zoom", "reason" : "quarantined", "countsAsFailure" : false } ],
  "upToDate" : [ "google-chrome" ]
}
```

Item `state`: `done`, `failed`, `skipped`, `stillRunning`.

### overall

| Value | Meaning |
|---|---|
| `OK` | Everything needed was done, or nothing was needed. |
| `FAILED: id,...` | These items failed. Includes a failed pre-install hook and `cancelled at cap` (since 1.5.1). |
| `STILL RUNNING: id,...` | These installs were still running at the cap. |
| `QUARANTINED: id,...` | Skipped after repeated failures. |
| `SKIPPED: id (reason), ...` | Out of date but not installed this run, and not a failure, so it retries next boot. Either dropped before the window opened, e.g. `zscaler (cached package missing)` or `cisco (hook not trusted)` (since 1.4.1), or skipped during the run, e.g. `zscaler (not started (cap))` or `Jamf Pro server unreachable` (since 1.5.1). Apps that simply aren't installed (with **Install if missing** off) aren't listed. |
| `BLOCKED: reason` | Nothing could run (e.g. `swiftDialog missing or untrusted`). See [[Troubleshooting]].. |
| `DISABLED` | `enabled` is `false`. |
| `OS BELOW MINIMUM: macOS 26.1 < 27` | The Mac is older than `minimumOSVersion`. Nothing ran. |
| `CONFIG ERROR: ...` | The global config is invalid. |
| `ERROR: ...` | Internal problem (e.g. boot session unknown, could not save state). |

Several can be joined with `; `, e.g. `FAILED: zoom; QUARANTINED: slack` or `SKIPPED: zscaler (cached package missing)`.

## Extension attribute

Add `Packaging/threshold-ea.sh` as a Jamf script EA (data type *String*). It reports `overall`, plus:

- `NO RESULTS`: not installed, hasn't run yet, or `results.json` is damaged.
- `TEST MODE: ...` prefix: the test marker is present. **Never expected in production.**

Useful smart groups:

| Group | Criteria |
|---|---|
| Threshold healthy | EA *is* `OK` |
| Threshold problems | EA *like* `FAILED` **or** *like* `STILL RUNNING` **or** *like* `QUARANTINED` |
| Threshold blocked | EA *like* `BLOCKED` |
| Threshold misconfigured | EA *like* `CONFIG ERROR` |
| Threshold test mode (alert!) | EA *like* `TEST MODE` |

After a run that installed anything, Threshold runs `jamf recon` in the background, so the EA updates soon after login.

## threshold check

Validate a profile on a Mac without installing anything or showing UI:

```sh
sudo "/Library/Application Support/Threshold/threshold" check
```

Prints JSON: `testMode`, the parsed `config`, `invalidItems` with reasons, and `plan` (`work`, `skipped` with reasons, `upToDate`). Exits 2 with `{"error": ...}` on a global config error.

Other commands: `threshold version`; `threshold daemon` is what the LaunchDaemon runs.

## Logs

```sh
# unified log
log show --predicate 'subsystem == "com.qlabs.threshold"' --last 1d --info

# file
cat /Library/Logs/Threshold/threshold.log
```

The log shows the boot plan, the login plan, safety results, each item's outcome and the final `overall`.
