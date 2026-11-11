# Getting Started

Set up Threshold on one test Mac in Jamf Pro. At the end, Threshold will update one app at login.

You need: a test Mac (Apple silicon, macOS 14+) and the files from the [latest release](https://github.com/qlabssoftware/threshold/releases/latest):
- `Threshold-<version>.pkg`
- `com.qlabs.threshold.schema.json`
- `threshold-ea.sh` (optional)

---

## Step 1: Install swiftDialog

Threshold uses [swiftDialog](https://github.com/swiftDialog/swiftDialog) for its screen: 3.0.1 or later for the modern card view, or 2.5.0 or later for the classic list. Install it on the test Mac with a normal Jamf policy.

> Threshold won't install swiftDialog for you. Without it, Threshold does nothing.

## Step 2: Install Threshold

1. In Jamf Pro, upload `Threshold-<version>.pkg` (**Settings → Packages**).
2. Create a policy:
   - **Package:** `Threshold-<version>.pkg`
   - **Trigger:** Recurring Check-in
   - **Frequency:** Once per computer
   - **Scope:** your test Mac

**Or install it during PreStage enrollment:** the package is a signed distribution package, so you can add it under **PreStage Enrollments → your PreStage → Enrollment Packages** (it must be on a cloud or HTTPS distribution point). Install swiftDialog the same way so both are there before the first login.

> At the first login after Setup Assistant, Threshold runs like any other first login. Apps that aren't installed yet are skipped, so usually nothing happens. If you also use a swiftDialog onboarding tool at first login (for example Setup Your Mac), scope the Threshold profile to a smart group that leaves out Macs still onboarding, so the two screens don't overlap. Threshold does nothing without its profile.

It's safe to install while someone is working. Nothing appears until the next restart (exception: if the Mac restarted less than 10 minutes ago, it counts as that restart's login).

## Step 3: Create the install policy for your app

Threshold doesn't install apps itself. It runs a Jamf policy for each one. Example with Google Chrome:

1. Create a policy that installs Chrome.
2. **Trigger:** Custom, event name `threshold-chrome`
3. **Frequency:** Ongoing
4. **Scope:** your test Mac

## Step 4: Create the configuration profile

1. **Computers → Configuration Profiles → New**
2. Add **Application & Custom Settings → External Applications → Add**
3. **Source:** Custom Schema. **Preference domain:** `com.qlabs.threshold`
4. Paste the contents of `com.qlabs.threshold.schema.json`. You now get a form.
5. Under **Items**, click **Add**, then choose **Jamf policy (custom trigger)**. Fill in:

   | Field | Value |
   |---|---|
   | ID | `google-chrome` |
   | App path | `/Applications/Google Chrome.app` |
   | Target version | the Chrome version you want everyone on |
   | Jamf trigger | `threshold-chrome` |

   (Choose **Cached package** instead to install a package from the Jamf Waiting Room. See [[Package Values]] for how to get the SHA-256 and Team ID.)

6. Scope the profile to your test Mac and save.

## Step 5: Check it (optional)

On the test Mac, in Terminal:

```sh
sudo "/Library/Application Support/Threshold/threshold" check
```

Your item should appear under `work` (it will be updated) or `upToDate` (it's already current).

## Step 6: Restart and log in

For the test, make sure Chrome on the Mac is **older** than `targetVersion`.

Restart and log in. You'll see:
1. The screen blurs with a progress window.
2. Chrome goes **Waiting → Installing → Verifying → Done**.
3. The blur lifts and the desktop is ready.

Check the result:

```sh
cat "/Library/Application Support/Threshold/results.json"
```

`"overall" : "OK"` means it worked.

---

## Next steps

- **Report results to Jamf:** add `threshold-ea.sh` as an extension attribute (**Settings → Extension Attributes → New**, input type **Script**). See [[Results and Monitoring]].
- **VPN clients and other network apps:** install from a cached package instead. See [[Recipes]].
- **All settings:** [[Configuration Reference]].
- **Something didn't work?** [[Troubleshooting]].
