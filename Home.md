# Threshold

> **Download:** [latest release](https://github.com/qlabssoftware/threshold/releases/latest) (signed and notarized .pkg). Pilot on a few Macs first.

Threshold makes sure every Mac is up to date **before** the user starts working. At the first login after each restart it checks the apps you list, and if any are behind it blurs the screen, installs the updates, verifies them and releases the desktop. Combined with a regular forced restart, updates land without prompts, deferrals or nagging.

- **MDM-controlled.** One configuration profile (`com.qlabs.threshold`). Nothing on the Mac to click.
- **Invisible when there's nothing to do.** No blur, no window, no delay if every app is current.
- **Never strands a user.** The blur always lifts at a time limit (default 5 min). Installs in progress are never killed.
- **Jamf or cached packages.** Run a Jamf policy custom trigger, or install a package already on disk (best for VPN/ZTNA clients, which need no network to install).
- **Self-limiting.** An item that keeps failing is quarantined so it can't blur every login.

## Pages

| Page | For |
|---|---|
| [[Getting Started]] | Pilot on one Jamf Mac in about 20 minutes |
| [[How It Works]] | The login flow, the cap rule, network wait, quarantine |
| [[Configuration Reference]] | Every profile key |
| [[Package Values]] | How to get a package's SHA-256, Team ID and version |
| [[Recipes]] | Copy-paste profiles: VPN client, Jamf policy, Chrome, hooks |
| [[Results and Monitoring]] | `results.json`, the extension attribute, logs, `threshold check` |
| [[Troubleshooting]] | What each result means and how to fix it |
| [[Security and Trust]] | What Threshold will and won't run as root |
| [[Testing]] | The Tart VM end-to-end suite |
| [[Uninstall]] | Removing it cleanly |
| [[FAQ]] | Short answers |

## Requirements

- Apple silicon, macOS 14 or later
- [swiftDialog](https://github.com/swiftDialog/swiftDialog) 3.0.1 or later (2.5.0 works, with the classic window)
- An MDM that can deploy a custom settings payload
- Jamf Pro, only if you use `jamfTrigger` items

## Acknowledgements

Threshold wouldn't be possible without [swiftDialog](https://github.com/swiftDialog/swiftDialog) by **Bart Reardon**. The blurred full-screen window, the live progress list and the "still updating" message are all swiftDialog. Huge thanks to Bart and everyone who contributes to swiftDialog for building and maintaining such a great tool for the Mac admin community. 🙏

swiftDialog is MIT-licensed and installed separately; Threshold doesn't include it.

---
Threshold is free and open source under the [Apache License 2.0](https://github.com/qlabssoftware/threshold/blob/main/LICENSE).
