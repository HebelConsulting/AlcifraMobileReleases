# Alcifra Mobile — public releases

The Alcifra mobile app (Android), published here for installation **without Google Play**. Every release carries
the signed APK (`Alcifra-<version>.apk`), its `mapping.txt` and the app manual. The app is also on Google Play under
the same package name and signed with the **same key** (Play App Signing uses our release certificate), so this APK
installs beside a Play install, and switching between the two channels needs no uninstall.

## Install once

1. Open **Releases** and download the newest `Alcifra-<version>.apk`.
2. Open the file and allow installing from this source when Android asks.
3. Start the app and enter the address of your Alcifra installation, then sign in with your account. The app carries
   no subscription of its own — what you may use is decided by your installation and your account's licence.

## Updates with Obtainium (recommended)

[Obtainium](https://github.com/ImranR98/Obtainium) follows these releases and hands each new APK to Android's own
installer — the closest thing to Play's auto-update without Play.

1. **Add App** in Obtainium and paste this repository's address: `https://github.com/HebelConsulting/AlcifraMobileReleases`
2. Obtainium recognises a GitHub source. Set the APK filter to **`^Alcifra-.*\.apk$`**, so the manual and
   `mapping.txt` beside it are never mistaken for the app.
3. Leave **Include prereleases** off, and switch **Auto-update** on.
4. Press refresh: the newest tag (for example `v0.36.0`) downloads and updates the app in place.

The releases here are made by the same pipeline that feeds Google Play, the iPhone/iPad build and the vendor app
repository, from the same commit — so a sideloaded phone and a Play phone run identical builds.
