# Uninstall

```sh
sudo Packaging/uninstall.sh
```

Or add `uninstall.sh` as a Jamf script and run it from a policy.

It stops the daemon, dismisses any Threshold dialog, and removes the binary, LaunchDaemon, state, results, logs and the package receipt. Safe to run when nothing is installed.

Remove these separately in Jamf:
- the configuration profile (`com.qlabs.threshold`)
- the extension attribute
- any `threshold-*` custom-event policies

**To just pause Threshold** without uninstalling, set `enabled` to `false` in the profile.
