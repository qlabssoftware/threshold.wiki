# Configuration Reference

Preference domain: **`com.qlabs.threshold`**. Only managed (MDM-delivered) preferences are read; anything a user sets locally is ignored.

Jamf Pro users: load `Packaging/com.qlabs.threshold.schema.json` as a custom schema and you get a form for all of this. Others: start from `Packaging/example.mobileconfig`.

## How the profile is laid out

The profile has two levels:

1. **Settings** at the top level. They apply to Threshold as a whole: when it runs, how long the blur stays, what the window says. All are optional.
2. **`items`**, also at the top level: the list of apps to update. Each entry in the list is one app, with its own keys (`id`, `appPath`, `targetVersion`, ...).

```xml
<dict>
    <!-- Settings: Threshold as a whole -->
    <key>minimumOSVersion</key>
    <string>27</string>
    <key>capSeconds</key>
    <integer>300</integer>

    <!-- Apps: one <dict> per app, installed in this order -->
    <key>items</key>
    <array>
        <dict>
            <key>id</key>               <string>cisco-secure-client</string>
            <key>displayName</key>      <string>Cisco Secure Client</string>
            <key>appPath</key>          <string>/Applications/Cisco/Cisco Secure Client.app</string>
            <key>targetVersion</key>    <string>5.1.6.103</string>
            <key>source</key>           <string>jamfTrigger</string>
            <key>trigger</key>          <string>threshold-cisco</string>
        </dict>
        <dict>
            <key>id</key>               <string>zscaler</string>
            <!-- ... -->
        </dict>
    </array>
</dict>
```

The only thing a working profile needs is `items` with at least one app. Each time a vendor ships an update, edit that app's `targetVersion` (and `sha256` for a cached package).

## Settings

Top-level keys. All optional.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `enabled` | boolean | `true` | Kill switch. `false` = do nothing, report `DISABLED`. |
| `minimumOSVersion` | string | none | Only run on this macOS or later, e.g. `27` runs on macOS 27, 27.x, 28 and later. On an older macOS Threshold does nothing (no blur, no installs) and reports `OS BELOW MINIMUM`. See [Recipes](Recipes#hold-updates-until-a-macos-upgrade). Empty = any macOS. |
| `capSeconds` | integer 30–3600 | `300` | When the blur lifts, no matter what. See [How It Works](How-It-Works#the-cap-rule). |
| `title` | string | `Updating your Mac` | Dialog title. |
| `message` | string | `Installing important updates. This usually takes a few minutes.` | Dialog message. |
| `icon` | string | none | Dialog icon: path or URL (your logo). |
| `windowStyle` | string | `modern` | `modern`: app cards with a progress bar (swiftDialog 3.0.1+). `classic`: a simple list. With swiftDialog older than 3.0.1, Threshold uses `classic` automatically. Both follow the user's light or dark mode. |
| `blurScreen` | bool | `true` | `false`: no blur; the progress window shows over a usable desktop (it still can't be closed, unless you set `quitKey`). For testing and gentler rollouts. Users can work, or restart, while updates install. |
| `statusLog` | string | none | Full path of a log file (e.g. `/var/log/install.log`). While an app waits or installs, the newest line of the log is shown under it, with the timestamp, host and process prefix removed. Users see this text. |
| `supportText` | string | `If this keeps happening, contact IT.` | Shown when something fails (classic window only). |

### Advanced

The defaults suit most fleets.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `networkWaitSeconds` | integer 0–300 | `30` | How long to wait for the Jamf Pro server at login before skipping Jamf items. Counts against the cap. `0` = don't wait. |
| `maxConsecutiveFailures` | integer ≥ 1 | `3` | Failures in a row (same target) before an item is quarantined. |
| `minBatteryPercent` | integer 0–100 | `20` | On battery, skip installs below this. |
| `requireAC` | boolean | `false` | Only install on AC power. |
| `minFreeDiskGB` | number ≥ 0 | `5` | Skip installs below this much free space. |
| `quitKey` | string, one letter or digit | none | Admin escape hatch: **Cmd + this key** closes the Threshold window and lifts the blur. Updates already installing keep going in the background and results are still recorded. Not set = the window can't be closed from the keyboard. Anyone who learns the key can skip the window, so avoid common shortcuts (`q`, `w`, `c`, `v`) and don't publish it to users. Since 1.5.0. |
| `ignoredUsers` | array of strings | `[]` | Short names that never trigger Threshold (local admin, kiosk). |

**An invalid setting means nothing runs** (`CONFIG ERROR: ...`). It never locks the screen.

### Fixed values (not configurable)

- swiftDialog ≥ 2.5.0 at `/usr/local/bin/dialog`, else the binary inside `/Library/Application Support/Dialog/Dialog.app`.
- jamf at `/usr/local/bin/jamf`, else `/usr/local/jamf/bin/jamf`.
- Health checks: 60 s each. Hook scripts: 120 s each. Both always within the cap.

Removed keys (`swiftDialogPath`, `jamfBinaryPath`, `minSwiftDialogVersion`, `healthTimeoutSeconds`, `hookTimeoutSeconds`, `networkCritical`) are ignored if an old profile still sets them.

## Apps (`items`)

`items` is an array. Each entry is a dictionary describing one app. Threshold checks them at login and installs the out-of-date ones one at a time, in list order.

`id` is the app's short, unique name inside Threshold. Users never see it; they see `displayName`. It's what `results.json`, the extension attribute (`FAILED: zscaler`), `threshold check` and the failure count use, so keep it the same over time: renaming it starts the app's failure count over.

### Required

| Key | Type | Meaning |
|---|---|---|
| `id` | string | The app's short name in results and logs (see above). Letters, digits, `.` `_` `-`. Unique within `items`. |
| `appPath` **or** `versionCommand` | string | Where to read the installed version: an app bundle, or a shell command (run as root with `/bin/sh -c`, 30 s limit) that prints the version. Exactly one. |
| `targetVersion` | string | Minimum acceptable version. **Always use a string** (`"5.10"`, not `5.10`; a plist real turns `5.10` into `5.1`). |
| `source` | `jamfTrigger` / `cachedPackage` | Where the installer comes from. |

### Required by source

| Source | Keys |
|---|---|
| `jamfTrigger` | `trigger`: Jamf custom event name, no spaces. |
| `cachedPackage` | All three are required. `packagePath`: absolute path to the `.pkg`, in a root-owned folder. `sha256`: 64 hex characters. `teamID`: 10-character Apple Team ID of the signer. If the package is missing or fails a check at login, the app is skipped (reported as `SKIPPED`) unless it has a `fallbackTrigger`. |

### Optional

| Key | Type | Default | Meaning |
|---|---|---|---|
| `displayName` | string | `id` | Name in the dialog. |
| `icon` | string | the app's icon | Icon for the dialog row. |
| `versionKey` | string | `CFBundleShortVersionString` | Info.plist key to read (e.g. `CFBundleVersion`). |
| `fallbackTrigger` | string | none | `cachedPackage` only. Jamf event to run if the package is unusable. |
| `installIfMissing` | bool | `false` | `true`: if the app isn't on the Mac (new builds), install it, then verify the version from `appPath` as usual. `false`: missing apps are skipped. |
| `healthProcess` | string | none | After install, this process must be running. |
| `healthCommand` | string | none | After install, this shell command (run as root) must exit 0. |
| `healthURL` | string | none | After install, this http(s) URL must respond. |
| `timeoutSeconds` | integer > 0 | `capSeconds` | Per-item limit. |
| `preInstallScript` | string | none | Absolute path. Runs before install; failure skips the item. |
| `postInstallScript` | string | none | Absolute path. Runs after the version check; failure marks it failed but doesn't undo the install. |

Any `health*` key turns on the health check for that item. Use them for VPN/ZTNA clients so nobody gets released onto a Mac with no network.

**An invalid app entry is skipped and reported; the other apps still run.**

## Finding the values

Step-by-step instructions: [[Package Values]].

```sh
# installed version
defaults read "/Applications/Google Chrome.app/Contents/Info" CFBundleShortVersionString

# sha256 of a package
shasum -a 256 MyApp.pkg

# Team ID of a signed package (the 10 characters in parentheses)
pkgutil --check-signature MyApp.pkg
```
