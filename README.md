# YardLink for Lymow

A free app for the **Lymow One Plus** robot mower, for Windows, Linux and Mac.

YardLink is unofficial, not made by Lymow. Lymow's R&D team reviewed it and
approved sharing it with the community.

It signs in with your own Lymow account (email and password, Google or
Apple) and talks to your mower through
Lymow's cloud, the same way the phone app does. It does not change the mower
or its firmware.

## Download

**[Get the latest version](https://github.com/HalcyonLogic/yardlink-releases/releases/latest)**.

**Windows:** download `YardLink-for-Lymow-Setup-<version>.exe` and run it.

- Windows 10 or 11, 64-bit.
- Installs for your Windows user only, with no administrator rights needed.
- Uninstall from Windows Settings > Apps.

**Linux:** download `yardlink-for-lymow_<version>_amd64.deb`, then install it:

    sudo apt install ./yardlink-for-lymow_<version>_amd64.deb

- Ubuntu 22.04 or later, 64-bit (x86-64). Tested on Ubuntu 22.04 and 24.04;
  distributions based on them, such as Zorin OS 17 or later, Linux Mint 21 or
  later and Pop!_OS 22.04 or later, should work too.
- YardLink then appears among your apps.
- Uninstall with `sudo apt remove yardlink-for-lymow`.

**Mac:** download
`YardLink-for-Lymow-<version>-mac-universal.dmg` from the
[latest version](https://github.com/HalcyonLogic/yardlink-releases/releases/latest),
open it and drag YardLink for Lymow into Applications.

- macOS 12 or later; one download for Apple silicon and Intel Macs.
- It isn't notarised by Apple: the first time, open it once, then click
  **Open Anyway** in System Settings > Privacy & Security.
- Uninstall by dragging it from Applications to the Bin.

## What it does

- Status, battery, signal, live map and camera, with the map shown under the
  camera view
- Several mowers on one account: switch between them, as in the phone app,
  or see them all on one map with All Mowers
- Mowing progress as the mower reports it: cut ground filled in, finished
  zones solid
- Start, pause, dock, mow all zones or chosen zones
- Drive a stuck mower free from the camera screen, with the blades off and
  at low speed; it stops as soon as you let go
- Mowing History: each run's map, stats and alerts, as in the phone app
- Mowing settings, global, per zone and per passage
- Scheduled tasks, the same as the phone app's Task Setup
- Mower errors explained in the Lymow app's own words, with how to fix them
- Alerts as desktop notifications
- Tells you when a newer YardLink is published (checked once a day; can be
  turned off)
- Extras, each with its own switch: days since each zone was mowed, an aerial
  photo under the map, export of the mowing history to a spreadsheet,
  maintenance reminders, and Do Not Disturb that follows the sun

It opens in a phone-shaped window that looks and works like the Lymow app.
**Switch to desktop layout**, on the Home screen, gives a larger layout with
the map beside the controls; switch back any time on the Me screen.

You set up the mower itself in the Lymow phone app. YardLink then finds it on
your account.

## Is it safe?

- Each release lists its VirusTotal scan and SHA-256 checksum, so you can
  check that your download is the file that was scanned.
- The app isn't code-signed, so Windows may say "unknown publisher". Click
  **More info**, then **Run anyway**. AVG or Avast may analyse it for a moment
  the first time it runs.
- Your sign-in is stored only on your computer: encrypted by Windows, on Linux
  in your desktop's keyring (or a file only your user can read), on a Mac in
  your login keychain. The app
  talks only to Lymow's cloud, the free Open-Meteo weather service, and
  GitHub, to check for a newer YardLink. If you turn on the photo under the
  map, it also fetches aerial photos of your yard from the photo provider
  for your area (Swiss, Dutch, French or US government imagery, or Esri).
- At Lymow's request the source code isn't public. If you'd like to review it,
  open an issue here and it can be shared with you privately.

## Feedback

Bug reports and ideas are welcome in
[Issues](https://github.com/HalcyonLogic/yardlink-releases/issues).

## License

MIT, see [LICENSE](LICENSE). The license covers the app as distributed. The
source code is private at Lymow's request; you can ask to review it by opening
an issue. Lymow and Lymow One Plus are Lymow's. YardLink is
not affiliated with or endorsed by Lymow.
