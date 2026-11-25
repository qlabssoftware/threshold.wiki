# FAQ

**Does it install apps a Mac doesn't have?**
No. Not installed → skipped. Use your normal Jamf enrollment or Self Service policies for first installs.

**Does it run at every login?**
No. Only the first login after a restart. Pair it with a forced-restart policy (e.g. weekly) so updates land regularly.

**What if nothing needs updating?**
Nothing happens. No blur, no window.

**Can a user get stuck behind the blur?**
No. It lifts at `capSeconds` (default 5 min) no matter what, and the dialog has its own timer in case the daemon dies.

**Can an admin close the window early?**
Yes, if you set `quitKey` in the profile (1.5.0+): Cmd + that key closes the window and lifts the blur. Updates already installing keep going in the background. Without `quitKey`, nobody can close it from the keyboard; remotely, `sudo pkill -f "/Library/Application Support/Threshold/run/"` closes it.

**Will it kill an installer that's taking too long?**
Never. The blur lifts, the install continues, and the user sees a small "still updating, don't restart" window.

**What if Wi-Fi isn't connected yet at login?**
Jamf items wait up to `networkWaitSeconds` (default 30) showing "Waiting for network". Cached packages don't need the network at all. See [How It Works](How-It-Works#network-wait).

**Cached package or Jamf policy?**
Cached for anything network-related (VPN, ZTNA, proxy agents); Jamf for the rest. Best of both: cached with `fallbackTrigger`. See [[Recipes]].

**Does it handle macOS updates?**
No. It updates apps. Use DDM software update enforcement for macOS.

**Does it replace Jamf patch management / Installomator?**
No, it complements them. Your policies (including Installomator scripts) do the installing; Threshold decides *when* (at login, before work starts), shows progress, verifies the result, and stops retrying broken items.

**Do I need Jamf?**
Only for `jamfTrigger` items. Cached-package-only setups work with any MDM that can deliver a custom settings profile and place the package.

**Why must `targetVersion` be a string?**
In a plist, a number like `5.10` is stored as a real and reads back as `5.1`. Strings keep every digit.

**Is the blur a security control?**
No. It's a strong nudge. A determined admin user can get around it.

**Does it work on Intel Macs?**
No. Apple silicon, macOS 14+.

**How do I test a profile without restarting?**
`sudo "/Library/Application Support/Threshold/threshold" check`. See [Results and Monitoring](Results-and-Monitoring#threshold-check).

## Can I change how the window looks?

Set **Window style** in the profile:

- **Modern** (default): each app is a card with its icon, a green check when done, a red ✕ with the reason when it fails, and a progress bar. Needs swiftDialog 3.0.1 or later.
- **Classic**: a simple list with a status next to each app. Works with swiftDialog 2.5.0 or later.

If a Mac has swiftDialog older than 3.0.1, Threshold uses Classic there automatically. Both follow the user's light or dark mode. Title, message and icon apply to both.

Note: the modern window uses swiftDialog's shared command file, `/var/tmp/dialog.log`, while it is on screen (swiftDialog's Inspect Mode always reads that file). Threshold creates it fresh, owned by root, and removes it when the window closes. Avoid running another swiftDialog script at the same moment as the login update.

## Can I see what's happening while the blur is up?

Two settings help, and both work with any MDM:

- **Status log** (`statusLog`): the full path of any log file. While an app waits or installs, the newest line of that log appears under the app, for example `PackageKit: Extracting files`. `/var/log/install.log` is a good choice. Your own install scripts can write their own log and you can point Threshold at it. Users see the text, so keep noisy or sensitive logs for test Macs. It shows the newest line of the whole file, so other activity in the same log can briefly appear.
- **Blur the screen** (`blurScreen`) off: on a test Mac, the progress window shows without the blur, so you can open Terminal, run `tail -f` on any log, and see any window a policy opens (for example a hidden `xcode-select --install` prompt).

## Does the Mac stay awake during updates?

Yes. While the blur is up, Threshold keeps the display and the Mac awake (like `caffeinate`). If an install is still running when the blur lifts, the Mac stays awake until it finishes; the display may sleep as usual. When everything is done, normal sleep settings apply again. Closing the lid still sleeps a laptop.

## Can Threshold install apps on new builds?

Yes. Turn on **Install if missing** (`installIfMissing`) for each app that should be installed when it isn't on the Mac yet. Threshold then installs it at the first login and checks the version from the App path as usual. Leave it off for apps that should only be updated where people already have them.

Every Mac in the profile's scope that lacks the app will get it, so scope the profile (or a separate new-build profile) accordingly.
