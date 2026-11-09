# FAQ

**Does it install apps a Mac doesn't have?**
No. Not installed → skipped. Use your normal Jamf enrollment or Self Service policies for first installs.

**Does it run at every login?**
No. Only the first login after a restart. Pair it with a forced-restart policy (e.g. weekly) so updates land regularly.

**What if nothing needs updating?**
Nothing happens. No blur, no window.

**Can a user get stuck behind the blur?**
No. It lifts at `capSeconds` (default 5 min) no matter what, and the dialog has its own timer in case the daemon dies.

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
