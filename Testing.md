# Testing

## Unit tests

```sh
swift test
```

211 tests cover config parsing, planning, the runner (cap rule, waiting vs installing, network wait, fallback trigger), safety checks, trust rules, the dialog presenter and the full login lifecycle, all with fake clocks and processes.

## End-to-end on a Tart VM

Real reboots, real logins, real swiftDialog, real `installer`, on a macOS VM. Jamf is replaced by a mock.

### Setup

Needs [Tart](https://tart.run) on an Apple silicon Mac.

```sh
Scripts/build-pkg.sh          # the package under test
E2E/make-fixtures.sh          # dummy app packages (1.0, 2.0, failing, hanging)
E2E/vm.sh up                  # clone macos-tahoe-base, install swiftDialog, fixtures, mock jamf, Threshold
```

The VM (`threshold-e2e`, user `admin`/`admin`) runs in **test mode**: config comes from `test-config.plist` because an unmanaged VM can't receive a profile. See [Security and Trust](Security-and-Trust#test-markers).

### Run

```sh
E2E/scenarios.sh all     # or a number 1-9
```

| # | Scenario | Expect |
|---|---|---|
| 1 | Already at target | `OK`, no blur |
| 2 | Cached package 1.0 → 2.0 | Blur once, `done`, version 2.0 |
| 3 | Jamf trigger 1.0 → 2.0 | Dialog shows Waiting then Installing, `done` |
| 4 | Installer hangs past a 60 s cap | Not killed, `STILL RUNNING`, small "still updating" window, blur gone |
| 5 | Cached package with wrong sha256 | Skipped, nothing installed, no blur |
| 6 | Failing package, 4 reboots | Fails 3×, quarantined on the 4th, no blur |
| 7 | Daemon `kill -9` mid-run | Dialog's own timer lifts the blur; restart doesn't re-blur |
| 8 | `enabled = false` | `DISABLED`, no blur |
| 9 | Log out and back in | No second run this boot |

### Watch it

```sh
tart stop threshold-e2e; tart run --vnc threshold-e2e
```

Open the printed `vnc://` address in Screen Sharing, log in as `admin`. Reboot the guest with:

```sh
tart exec threshold-e2e sudo -n /sbin/shutdown -r now
```

### Mock jamf

`E2E/mock-jamf.sh` is installed at `/usr/local/bin/jamf` in the guest:

- `jamf policy -event X` sleeps 5 s (the "waiting" phase), then installs `/Library/Threshold-E2E/X.pkg`.
- `jamf checkJSSConnection` fails while `/tmp/jamf-down` exists, so you can simulate no network:

```sh
tart exec threshold-e2e sudo touch /tmp/jamf-down    # server "down"
tart exec threshold-e2e sudo rm /tmp/jamf-down       # back up
```

### Teardown

```sh
E2E/vm.sh down       # stop
E2E/vm.sh destroy    # delete
```
