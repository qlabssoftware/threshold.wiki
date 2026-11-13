# Recipes

Profile snippets (the `items` array). Paste into the Jamf custom schema form, or into the `items` array of `example.mobileconfig`. Replace every version, hash and Team ID with your own.

## VPN client from a cached package, with a Jamf fallback

The pattern for anything the Mac needs to get on the network. Pre-cache the package with a Jamf policy (*Packages > Action: Cache*), which puts it in the Waiting Room. Threshold installs it at login with no network. If the cache is missing or stale, it runs the Jamf policy instead.

```xml
<dict>
    <key>id</key>                <string>cisco-secure-client</string>
    <key>displayName</key>       <string>Cisco Secure Client</string>
    <key>appPath</key>           <string>/Applications/Cisco/Cisco Secure Client.app</string>
    <key>targetVersion</key>     <string>5.1.6.103</string>
    <key>source</key>            <string>cachedPackage</string>
    <key>packagePath</key>       <string>/Library/Application Support/JAMF/Waiting Room/cisco-secure-client.pkg</string>
    <key>sha256</key>            <string>YOUR-64-CHARACTER-SHA256</string>
    <key>teamID</key>            <string>DE8Y96K9QP</string>
    <key>fallbackTrigger</key>   <string>threshold-cisco</string>
    <key>healthProcess</key>     <string>vpnagentd</string>
</dict>
```

Jamf side:
1. Policy **Cache Cisco**: package, action *Cache*, recurring check-in, once per computer per version.
2. Policy **Install Cisco**: same package, action *Install*, custom event `threshold-cisco`, frequency *Ongoing*.

Each version bump: new package in both policies, new `targetVersion` and `sha256` in the profile. How to get the SHA-256, Team ID and version: [[Package Values]].

## App from a Jamf policy

```xml
<dict>
    <key>id</key>              <string>google-chrome</string>
    <key>displayName</key>     <string>Google Chrome</string>
    <key>appPath</key>         <string>/Applications/Google Chrome.app</string>
    <key>targetVersion</key>   <string>130.0.6723.92</string>
    <key>source</key>          <string>jamfTrigger</string>
    <key>trigger</key>         <string>threshold-chrome</string>
</dict>
```

The policy for `threshold-chrome` must be scoped to the Mac and set to *Ongoing*. If it isn't scoped, it runs, nothing changes, and after 3 logins the item is quarantined ("version unchanged").

**Tip:** the policy can be anything that ends with the right version on disk: a package, an Installomator script, a vendor installer.

## Version from a command

For tools without an app bundle:

```xml
<dict>
    <key>id</key>               <string>mytool</string>
    <key>displayName</key>      <string>My Tool</string>
    <key>versionCommand</key>   <string>/usr/local/bin/mytool --version | awk '{print $2}'</string>
    <key>targetVersion</key>    <string>3.4.1</string>
    <key>source</key>           <string>jamfTrigger</string>
    <key>trigger</key>          <string>threshold-mytool</string>
    <key>healthProcess</key>    <string>mytoold</string>
</dict>
```

The command runs as root (`/bin/sh -c`, 30 s limit) and must print just the version. If it fails, times out or prints something that isn't a version, the item is skipped ("version unreadable"), nothing is installed. Test it in Terminal with `sudo sh -c '...'` first.

## Build number instead of marketing version

```xml
<key>versionKey</key>   <string>CFBundleVersion</string>
```

## Hooks

Quit an app before updating it, or reapply settings after:

```xml
<key>preInstallScript</key>    <string>/Library/Management/threshold/quit-zoom.sh</string>
<key>postInstallScript</key>   <string>/Library/Management/threshold/zoom-settings.sh</string>
```

Hooks must be root-owned and not writable by anyone else, all the way up to `/` (see [[Security and Trust]]). Deploy them with a package, not a script that writes them to a user-writable place.

## Branding

```xml
<key>title</key>         <string>Getting your Mac ready</string>
<key>message</key>       <string>We're installing a few updates. This takes a couple of minutes.</string>
<key>icon</key>          <string>/Library/Management/logo.png</string>
<key>supportText</key>   <string>Still stuck? Contact the Help Desk at x4357.</string>
```

## Exclude accounts

```xml
<key>ignoredUsers</key>
<array>
    <string>localadmin</string>
    <string>kiosk</string>
</array>
```

## Hold updates until a macOS upgrade

Deploy the profile now, but only run the updates once each Mac is on macOS 27 (or later):

```xml
<key>minimumOSVersion</key>
<string>27</string>
```

On macOS 26 Threshold does nothing at login and reports `OS BELOW MINIMUM: macOS 26.x < 27`. The OS upgrade restarts the Mac, so the first login on macOS 27 runs the updates. It also runs on later versions (27.x, 28), so you don't need to change the profile for future upgrades. Use `26.4` and similar to require a point release.

## Pause everywhere

Set `enabled` to `false` in the profile. Every Mac reports `DISABLED` and does nothing at login.
