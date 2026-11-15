# HubFolks — app releases

Installers for the HubFolks desktop app (macOS, Windows and Linux). The app updates itself once installed.
Desktop releases are tagged `v<version>`. The mobile apps are distributed through Google Play (Android) and TestFlight (iPhone and iPad), see below.

## Download

**Desktop**: latest release: **[Releases → Latest](https://github.com/hubfolks/hubfolks-releases/releases/latest)**

- **macOS** (Apple Silicon and Intel): `HubFolks-<version>-macOS-universal.dmg`
- **Windows** (64-bit): `HubFolks-<version>-windows-x64.exe`
- **Linux** (64-bit, experimental): `HubFolks-<version>-linux-x64.AppImage`

**Android** (tablets and phones, Android 7.0 or later): through **Google Play**, currently as a closed beta. Ask the HubFolks team to add you as a beta tester.

**iPhone and iPad**: through **TestFlight**, currently as a closed beta. Ask the HubFolks team to add you as a beta tester.

To join a beta or for any information, write to **contact@hubfolks.com** ([email](mailto:contact@hubfolks.com)).

## First launch

**macOS**

Since version 0.1.3, the macOS app is signed and notarized by Apple: it opens without any warning.

1. Open the `.dmg` and drag **HubFolks** into **Applications**.
   - If macOS asks for an administrator password, your account is not an administrator (common on company Macs). Drag **HubFolks** into the **Applications** folder of your home folder instead: in Finder, **Go → Home** (⇧⌘H), then open **Applications**. HubFolks runs and updates the same way from there.
2. Open HubFolks.
3. Updates install automatically: HubFolks offers **Restart now** when one is ready. If you installed 0.1.2 or earlier, install the latest `.dmg` once by hand.

**Windows**

The Windows build is not signed yet, so Windows shows a warning the first time.

1. Run `HubFolks-<version>-windows-x64.exe`.
2. If "Windows protected your PC" appears, click **More info**, then **Run anyway**.
3. Updates install automatically: HubFolks offers **Restart now** when one is ready.

**Linux** (experimental; Ubuntu 22.04 / 24.04)

1. Install libfuse2 first: `sudo apt install libfuse2` (on Ubuntu 24.04: `libfuse2t64`).
2. Make `HubFolks-<version>-linux-x64.AppImage` executable (`chmod +x`) and run it.
3. On Ubuntu 24.04, if the app does not start, run it with `--no-sandbox` (experimental workaround).
4. Updates install automatically, as on macOS and Windows.

**Android**

1. Once you are added as a beta tester, open the invitation link on the tablet or phone and accept to join the test.
2. Install **HubFolks** from Google Play.
3. Updates come through Google Play, like any other app.

**iPhone and iPad**

1. Install Apple's **TestFlight** app from the App Store.
2. Once you are added as a beta tester, open the invitation (email or link) on the iPhone or iPad and accept it in TestFlight.
3. Install **HubFolks** from TestFlight. New beta versions are offered in TestFlight.

## Sign in

On first launch, choose **Sign in** or **Create an account**: your browser opens the HubFolks site. Once you are signed in, come back to the app; your groups, notes and songs sync automatically.
