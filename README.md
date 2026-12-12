# Slipstream downloads

Installers for the Slipstream desktop app. Grab the latest from
[Releases](https://github.com/hello3928/slipstream-releases/releases/latest).

- Windows 10 or later: `Slipstream-<version>-windows-setup.exe`. Installs for your
  user only, no admin needed.
- macOS 11 or later: `Slipstream-<version>-macos.dmg`. Open it and drag Slipstream
  to Applications.

The app checks this page for new versions and installs them when you restart it.
Each release has an `update.json` signed with the Slipstream release key, and the
app won't install anything that doesn't match it. `SHA256SUMS` lists the checksum
of every file if you want to check a download yourself.

The builds aren't signed by Apple or Microsoft yet. On macOS, the first time you
open the app, go to System Settings > Privacy & Security and choose Open Anyway.
On Windows, choose More info > Run anyway if SmartScreen stops the installer.

Source for the protocol lives at [hello3928/slipstream](https://github.com/hello3928/slipstream).
