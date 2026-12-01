CarPlay Advanced Installer for Windows - version 1.3.4 (build 10)
======================================================
A Windows version of the Android "CarPlay Advanced Installer" app. It installs
st1ng's nbtevo-carplay-advanced onto a BMW / MINI NBT Evo head unit over a wired
ENET connection from your laptop: it unlocks SSH, backs up, downloads a release,
and installs. Developed by @Ghackt.

IMPORTANT
- Educational use only, on a car you own, at your own risk. Never operate while
  driving. Keep the car parked and the laptop powered during an install.
- This is a brand-new rewrite of the Android app for Windows. It has NOT been
  tested on a phone, a PC or a car yet. Try it carefully.

WHAT YOU NEED
- A Windows 10/11 PC (64-bit: CarPlayAdvancedInstaller.exe; ARM: the -arm64 exe).
- A USB-C-to-Ethernet adapter (if your laptop has no Ethernet port) and a BMW
  ENET (OBD-to-Ethernet) cable.
- The car's ignition on.

HOW TO RUN
1. Plug the ENET cable into the car's OBD port and your laptop's Ethernet port.
2. Double-click CarPlayAdvancedInstaller.exe. The app opens in its own window
   (no browser tabs or address bar; it uses the Microsoft Edge engine built into
   Windows). Closing the window quits the app; if an install or uninstall is
   still running, the app finishes it first and then exits.
   If Edge/Chrome cannot be found, the app opens in your default browser instead
   and quits a little while after you close that tab.
3. Windows may show a "Windows protected your PC" SmartScreen notice (the app is
   not code-signed) and a Firewall prompt. Choose "More info > Run anyway" and
   allow access on Private networks (the window talks to the app on 127.0.0.1
   only).

USING THE APP
- Step 01: "Laptop Ethernet interface" defaults to "Auto-detect
  (recommended)". The app watches the laptop's wired ports and picks the one
  the ENET cable is plugged into: it sends the BMW identification on each
  connected Ethernet port and uses the one where the car's gateway answers
  (the green line under Step 01 shows the port, its address and the gateway).
  Wi-Fi and virtual adapters (VPN, Hyper-V/WSL, VirtualBox, VMware, Bluetooth)
  are never picked. If the car doesn't answer yet (ignition off), the line
  turns amber and shows the best cable-connected port. You can still choose a
  port by hand from the same drop-down. Leave Gateway blank (auto-detect
  fills it in) or type it, then "Connect & Unlock SSH". When the relay reports
  SSH enabled it returns the HEAD UNIT IP (usually 169.254.x.x) and the app
  fills it into the Head Unit IP field for you. Enter the SSH password, then
  "Connect SSH". The app then identifies the head-unit software by hash.
- Step 02: pick the release source from the drop-down. Ghackt /
  Carplay-advanced-installer is the primary (default) source; you can switch to
  st1ng / nbtevo-carplay-advanced or to the releases bundled in the app (works
  offline). "View on GitHub" opens the source's releases page.
  Releases are listed newest first, with their date; the newest is marked
  "Newest", and one that appears while the app is open is marked "NEW".
  Releases without an installable .zip (only an .apk or the installer app
  itself) are hidden; the line next to the refresh controls says how many.
  Auto-refresh (on by default, every 5 min; 1/5/15/30/60 min selectable)
  re-checks GitHub in the background and pauses while an install is running.
  "Refresh Release History" checks right away. Next to it, "Show" filters the
  list: "Update File Only (recommended)", "Experimental", or "All releases"
  (newest always first). Your source, filter and auto-refresh choices are
  remembered. The list shows 5 releases at a time; scroll it for older ones.
  Pick a release (long notes scroll inside their box); the "Selected:" line
  names it. Then "Download Selected Version & Install". A backup is taken first.
- App updates: "Check for Updates" (top right) looks for a newer version of this
  app on GitHub; it also checks by itself when the app starts. When one is found
  the button reads "Update to vX.Y.Z": click it and the app downloads the
  update, replaces its own .exe, closes and reopens. Keep the app in a folder
  you can write to (Downloads, Desktop, Documents), not Program Files.
- Head unit: "Restart Head Unit" (parked only) and "Uninstall / Restore".
- Logs: Save / Copy the diagnostic log; "Open Folder" opens the data folder in
  your user profile (%APPDATA%\CarPlayAdvancedInstaller; logs live there --
  head-unit backups stay on the head unit in /var/opt/carplay-advanced-backups).

HEAD-UNIT SOFTWARE
  iDrive 6: detected from HmiMain3D; installs the turn-by-turn HUD directions
    and the HUD-only menu (the native HMI already provides CarPlay, so no HMI
    patch and no known-build hash are needed).
  iDrive 5: the full plugin patches the HMI, so the build must be one of the
    known ones below; any other iDrive 5 build gets the HUD directions only.
      ID5_1803-510-1749MA_Build_71
      ID5_1703-490-1650ZD_Build_139
      ID5_1807-490-1809H_Build_29   (CarPlay library hash not pinned yet)
      ID5_1903-490-1837J_Build_41   (also checks the mm-ipod hash)

NOTES & LIMITS
- SSH enable uses the same third-party relay as the phone app
  (wss://pretzel.bavarian-aa.uk:8443). Your PC needs internet for that and for
  downloading releases; the ENET link is used only for the car.
- The release you install must list your head-unit build, or its installer stops
  with "Unknown software" before changing anything.
- The app runs entirely on your PC (a local web page on 127.0.0.1). Nothing is
  uploaded anywhere except the normal GitHub and relay connections the phone app
  also makes.

DO NOT SELL THIS SOFTWARE.
