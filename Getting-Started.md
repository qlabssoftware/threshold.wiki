# Getting Started

A pilot on one Jamf-enrolled Mac. You'll end with Threshold updating one app at login.

## 1. Make sure swiftDialog is on the Mac

Threshold needs swiftDialog 2.5.0 or later and **never installs it itself** in front of a user. Deploy it with your usual Jamf policy first. If it's missing, Threshold does nothing and reports `BLOCKED`.

## 2. Upload and deploy the package

1. Download `Threshold-<version>.pkg` from the [latest release](https://github.com/qlabssoftware/threshold/releases/latest) and upload it to Jamf Pro (*Settings > Computer management > Packages*).
2. Create a policy: trigger *Recurring Check-in*, frequency *Once per computer*, scope your pilot Mac, add the package.

The package installs:
- `/Library/Application Support/Threshold/threshold` (the binary)
- `/Library/LaunchDaemons/com.qlabs.threshold.plist` (loaded right away)

Installing mid-session is safe: nothing blurs until the next restart.

## 3. Create the configuration profile

1. *Computers > Configuration Profiles > New > Application & Custom Settings > External Applications > Add > Custom Schema*.
2. Preference domain: `com.qlabs.threshold`.
3. Paste the contents of `Packaging/com.qlabs.threshold.schema.json`. You now get a form for every key.
4. Add one item. The simplest is a Jamf policy:
   - `id`: `google-chrome`
   - `appPath`: `/Applications/Google Chrome.app`
   - `targetVersion`: the version you want everyone on
   - `source`: `jamfTrigger`
   - `trigger`: `threshold-chrome`
5. Scope to the pilot Mac.

Then create a Jamf policy that installs Chrome with custom event `threshold-chrome`, frequency *Ongoing*, scoped to the same Mac. See [[Recipes]] for the cached-package (VPN) version.

## 4. (Optional) Extension attribute

*Settings > Computer management > Extension attributes > New*, input type *Script*, paste `Packaging/threshold-ea.sh`. It reports the last result (`OK`, `FAILED: ...`, etc.). See [[Results and Monitoring]].

## 5. Validate before restarting

On the Mac:

```sh
sudo "/Library/Application Support/Threshold/threshold" check
```

Confirm `testMode` is `false` and `plan.work` lists your item (or `upToDate` does, if it's already current). See [Results and Monitoring](Results-and-Monitoring#threshold-check).

## 6. Restart and log in

To see the blur, the installed version must be **below** `targetVersion`. After login you'll see the blurred progress screen, the item go *Waiting → Installing → Verifying → Done*, and then the desktop.

Check the result:

```sh
cat "/Library/Application Support/Threshold/results.json"
```

## Pilot checklist

- [ ] Package passes Gatekeeper: `spctl -a -vv -t install Threshold-<version>.pkg` shows `accepted` and `Notarized Developer ID`.
- [ ] `threshold check` shows `testMode: false` and the expected plan.
- [ ] `/usr/local/bin/dialog` and `/usr/local/bin/jamf` pass the [[Security and Trust]] rules (`ls -ld /usr/local /usr/local/bin`).
- [ ] Neither `THRESHOLD_TEST_MODE` nor `THRESHOLD_ALLOW_UNSIGNED` exists in `/Library/Application Support/Threshold/`.
- [ ] After a restart, `results.json` shows the plan you expected and `overall: OK`.
- [ ] Try it on Wi-Fi only (no Ethernet), to see how the network wait behaves at login.
