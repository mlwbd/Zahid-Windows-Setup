---
description: >-
  Follow this detailed guide to set up and customize your Windows installation
  with ease. Let's make your Windows experience smoother and more efficient! 🚀
---

# 💻Windows Setup💻

📋 Table of Contents

<details>

<summary>Click to Expand Table of Contents</summary>

1. [Installing Windows](./#1-installing-windows)
   * [Downloading Windows](./#id-11-downloading-windows)
   * [Customizing Windows](./#id-12-customizing-windows)
   * [Ghost Toolbox Utilities](./#id-13-ghost-toolbox-utilities)
2. [Setting Up Software](./#id-2-setting-up-software)

* [Installing from Ghost Toolbox](./#id-2.1-installing-from-ghost-toolbox)
* [Installing from Microsoft Store](./#id-2.2-installing-from-microsoft-store)
* [Installing from Other Sources](./#id-2.3-installing-from-other-sources)
* [Customizing Software Settings](./#id-2.4-customizing-software-settings)

3. [Setting Up Browser](./#id-3-setting-up-browser-extensions)
4. [Setting Up Android](./#4-setting-up-android)

</details>

***

## 1️⃣ Installing Windows <a href="#id-1-installing-windows" id="id-1-installing-windows"></a>

### <mark style="color:green;">1.1 - Downloading Windows</mark> <a href="#id-11-downloading-windows" id="id-11-downloading-windows"></a>

<mark style="color:yellow;">**Download a Custom Windows Build**</mark>

* Visit [Ghost Spectre](https://ghostclouds.xyz/wp/w11-24h2-pro/) for a lightweight, customizable Windows version (Prefer LTSC iot).
* Extract the downloaded file using the provided password.

<mark style="color:yellow;">**Backup Drivers**</mark>

* Almost all drivers get installed automatically after a fresh Windows install and 1–2 reboots.
* [<mark style="color:red;">Fix Driver Problems</mark>](https://www.thewindowsclub.com/download-drivers-for-unknown-devices-or-hardware)
* [Alpha10 WinRepair](https://github.com/A10Computer/WinRepair#-english) (Windows Repair Tool. It is a toolbox to fix common Windows problems quickly)

<mark style="color:yellow;">**Choose the Version**</mark>

* Opt for the **Pro Compact + Defender** version for optimal performance.
* Superlite for old pc and fast perfromance

<mark style="color:yellow;">**Fresh Installation or Upgrade**</mark>

* For fresh installs: Don't worry about data loss; it's stored in the `windows.old` folder (C drive).
* For upgrades: Retain files and apps, then clean up old installations.
  * Go to **Disk Cleanup** → Select **C Drive** → **Clean Up System Files** → Delete **Old Windows Installation**.

<details>

<summary>📸 Screenshots</summary>

![Alt text](https://imgur.com/3NWJxxf.png)\
![Alt text](https://imgur.com/clGR79b.png)\
![Alt text](https://imgur.com/KmzNUJ2.png)

</details>

***

### <mark style="color:green;">1.2 - Customizing Windows</mark> <a href="#id-12-customizing-windows" id="id-12-customizing-windows"></a>

#### <mark style="color:yellow;">General Customizations</mark> <a href="#id-12-general-customizations" id="id-12-general-customizations"></a>

* Use a **Local Account** instead of a Microsoft Account for faster login.
* Activate Windows:
  *   Run this command in PowerShell as Administrator:

      ```powershell
      irm https://get.activated.win | iex
      ```
* **For Touchpad Issues**: Update **Synoptic Touchpad** via Microsoft Store.

#### <mark style="color:yellow;">Remove Legacy Software</mark> <a href="#id-12-remove-legacy-software" id="id-12-remove-legacy-software"></a>

* Remove outdated software (e.g., Paint, Media Player) via:
  * **Settings** → **Apps** → **Optional Features**.
  *   If unresolved, run this command in PowerShell as Administrator:

      ```powershell
      Disable-WindowsOptionalFeature -Online -FeatureName "WindowsMediaPlayer" -NoRestart
      ```

#### <mark style="color:yellow;">UI Preferences</mark> <a href="#id-12-ui-preferences" id="id-12-ui-preferences"></a>

* **Set Default View**: Change File Explorer view to **This PC**.
* **Turn Off Bitlocker**: Disable Bitlocker on drives to avoid encryption issues.
* **Taskbar Alignment**: Align the taskbar to the left.

#### <mark style="color:yellow;">Power Settings</mark> <a href="#id-12-power-settings" id="id-12-power-settings"></a>

* Customize **Lid & Power Button Controls** to suit your needs.

<details>

<summary>📸 Screenshots</summary>

![Alt text](https://imgur.com/9fQf7AX.png)\
![Alt text](https://imgur.com/CL5N7yH.png)\
![Alt text](https://imgur.com/B7xY3VD.png)\
![Alt text](https://imgur.com/1fO2NmH.png)

</details>

#### <mark style="color:yellow;">Network and Region Settings</mark> <a href="#id-12-network-and-region-settings" id="id-12-network-and-region-settings"></a>

* Enable **Metered Connection** for Wi-Fi to limit background data usage.
* Change **Language & Region** to **English (India)**.
* Switch **Date & Time Format** to a 12-hour clock.

<details>

<summary>📸 Screenshots</summary>

![Alt text](https://imgur.com/JXWvF9U.png)\
![Alt text](https://imgur.com/NMWyoeI.png)

</details>

#### <mark style="color:yellow;">Other Settings</mark> <a href="#id-12-other-settings" id="id-12-other-settings"></a>

* Turn off **Game Bar** and unnecessary startup programs.
* Enable and update **Virus & Threat Protection**.
* Enable **Clipboard** (press `Win + V`).

***

### <mark style="color:green;">1.3 - Ghost Toolbox Utilities</mark> <a href="#id-13-ghost-toolbox-utilities" id="id-13-ghost-toolbox-utilities"></a>

<mark style="color:yellow;">**Install essential components:**</mark>

* **Visual C++ Redistributables AIO** and **DirectX**.

<mark style="color:yellow;">**Set up Windows Recovery:**</mark>

<details>

<summary>📸 Screenshots</summary>

![Alt text](https://imgur.com/sNDlnfe.png)\
![Alt text](https://imgur.com/wP7gz44.png)\
![Alt text](https://imgur.com/n1i5c3G.png)\
![Alt text](https://imgur.com/LXtIlcR.png)\
![Alt text](https://imgur.com/PS8u0Kt.png)

</details>

<mark style="color:yellow;">**Turn off Search Highlights:**</mark>

![Alt text](https://imgur.com/7P9xzpe.png)\
![Alt text](https://imgur.com/bW6U9KV.png)<br>

#### <mark style="color:yellow;">Additional Resources:</mark>

* **Disk Partitioning**: Use [DiskBenchmark](https://www.diskgenius.com/free.php).
* **Fix Real-time Protection Issues**: [Watch Guide](https://www.youtube.com/watch?v=B22FMrO-vYM).
* **Reset Password or PIN**: [Watch Guide](https://www.youtube.com/watch?v=-0crAEE-6hA).
* **Identify Drivers Causing Blue Screens**: [Watch Guide](https://www.youtube.com/watch?v=Dw266cVGXic).

***

## 2️⃣ Setting Up Software <a href="#id-2-setting-up-software" id="id-2-setting-up-software"></a>

### <mark style="color:green;">2.1 - Installing from Ghost Toolbox</mark>

* Chrome/Mozilla/Edge (Install Webview its necessary for some Microsoft features, also remove Edge if you want)

### <mark style="color:green;">2.2 - Installing from Other Sources (Most Apps are Alternate in Rust, Fast & Open Source)</mark>

1. [Raven ](https://github.com/mjishnu/Raven)(MS Store Alternate work without account)
2. [Rustyfiles](https://github.com/gelenmedya/rustyfiles) (File Explorer + zip + everything + quicklook + taskbar + dock + + Awake)
3. [RENotepad ](https://github.com/nikkoxgonzales/RENotepad)(Notpad Alternate in Rust with extra features)
4. [Snapt ](https://github.com/vkardin/snapt)(for Screenshot in Rust)
5. [DriverHub ](https://github.com/aniketlab/DriverHub)(removing bloatware from mobile & drivers)
6. [Bulk Crap Uninstaller](https://www.bcuninstaller.com/) (Uninstaller)
7. [RBU ](https://github.com/5wi5wi/RBU-Rust-Bulk-Uninstaller)(BCU alternate in rust)
8. [Ezviz Studio](https://support.ezviz.com/download) (for camera control)
9. [Everything](https://www.voidtools.com/) (Search Files)
10. [Anything](https://github.com/prash-p/anything) (Everything alternate in rust)
11. [HTTP Toolkit](https://httptoolkit.com/) (network debugging)
12. [Mister Download Manager](https://misterdownloadmanager.com/) (Download Manager + Torrent + yt-dlp)
13. [Microsoft Office](https://filecr.com/windows/office-c2r-install/) (Productivity Suite, use [this](https://github.com/misal1337/windows-chosen-utilities) to dl iso and later activate with MAS)
14. [MassDesk](https://github.com/jauzin23/MassDesk)(Office product download + Activation)
15. [GenOffice](https://genoffice.ai/) (All in one Office + PDF + Markdown Alternate)
16. [ArtCraft Products](https://getartcraft.com/) (Rust Alternate for Office + PDF Reader)
17. [PaintCraft](https://github.com/replicraft/PaintCraft) (Paint Alternate)
18. [Capacities](https://capacities.io/) (Note-taking)
19. [QuickShare](https://www.android.com/intl/en_in/better-together/quick-share-app/) (Transfer between Phone & PC)
20. [Xender](https://www.xender.com/) (File Transfer)
21. [Tidedrop ](https://github.com/DRlFTER/tidedrop)(Quick Share alternate in rust)
22. [Nekodrop](https://github.com/zheznanohana/nekodrop) (Quick + MI + Oppo + Airdrop)
23. [TMPlayer](https://tmplayer.org/) (Telegram Video Player)
24. [PecoFence ](https://github.com/DayuanJiang/PecoFence)(Desktop Organization)
25. [Sumatra PDF](https://www.sumatrapdfreader.org/) (PDF Reader)
26. [cotapdf ](https://github.com/robexe7/cotapdf)(pdf reader in Rust)
27. [VLC](https://www.videolan.org/vlc/) (Video Player)
28. [Nitrate](https://nitrate.renner.dev/) (libmpv Rust Video Player)
29. [Rust Image Viewer](https://github.com/cosmokud/rust-image-viewer) (photo and video player in rust)
30. [Lightimage](https://github.com/k1tty-xz/lightimage) (light image viewer)
31. [Winget-tui](https://github.com/shanselman/winget-tui) (for Updating Apps)
32. [Rustcrosoft Store](https://github.com/pazrefaelsaadon-wq/rustcrosoft-store) (winget gui in rust)
33. [Altair App Store](https://github.com/dcryptoniun/AltairAppStore) (app store winget in rust)
34. [Winfsp](https://winfsp.dev/) (File System Proxy)
35. [Duck](https://github.com/itsfatduck/optimizerDuck) Optimizer (Windows Optimisation)
36. [FluentCleaner](https://github.com/builtbybel/FluentCleaner)(Cleaner App)
37. [quill](https://github.com/shinycake/quill) (Telegram Alternative in Rust)
38. [Argus](https://github.com/Ray-lea/Argus) (Task Manager in Rust)
39. [OpenWithView ](https://www.nirsoft.net/utils/open_with_view.html)(delete entrys of app in openwith)
40. [LetRecovery ](https://github.com/NORMAL-EX/LetRecovery)(backup & recovery tool)
41. [ZeroHook ](https://github.com/GS-ZeroHook/ZeroHook)(Game Tweaker)



***

## 3️⃣ Setting Up Browser <a href="#id-3-setting-up-browser-extensions" id="id-3-setting-up-browser-extensions"></a>

* I prefer _Chrome & Firefox_
* Setup Sync between mobile & PC for Chrome & Firefox
* Extension [List](https://raw.githubusercontent.com/mlwbd/Zahid-Windows-Setup/refs/heads/main/Windows%20App%20Settings/Extension%20Export%202026-11-28%2012-30-26.html) for Chrome & install same for Firefox
* Use [Proton VPN](https://chromewebstore.google.com/detail/proton-vpn-fast-secure/jplgfhpmjnbigmhklmmbgecoobifkmpa) for vpn
* Import [Ublock ](https://raw.githubusercontent.com/mlwbd/Zahid-Windows-Setup/main/Windows%20App%20Settings/ublock-settings.7z)Settings
* Copy [Paste ](https://raw.githubusercontent.com/mlwbd/Zahid-Windows-Setup/refs/heads/main/Windows%20App%20Settings/Enhancer-for-Youtube.txt)Enhancer for Youtube Settings
* Userscript Settings restore from dropbox sync in ScriptCat

***

## 4️⃣ Setting Up Android on Windows <a href="#id-4-setting-up-android" id="id-4-setting-up-android"></a>

* [ApkStart](https://github.com/RoutineMiku/apkstart)

***
