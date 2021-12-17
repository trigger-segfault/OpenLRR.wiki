# Running OpenLRR

Setup is nearly identical to getting a standard copy of LRR to run. So if you already have a working copy, then you're almost done. If not, then start with [[Running LEGO Rock Raiders]] before continuing.

This guide assumes you will be running OpenLRR in the `<project>/bin/` folder, but it's not a requirement.


## Requirements


1. See [[Files Checklist|Running-LEGO-Rock-Raiders#files-checklist]] for the list of common files that need to be placed in `<project>/bin/`.
2. Copy `OpenLRR.exe` and `OpenLRR-d.exe` from the project root folder into `<project>/bin/`.
3. Build `openlrr.dll` and/or `openlrr-d.dll` using instructions in the following section.


## Building

1. Open up `OpenLRR.sln` in VS 2019.
2. Change the configuration to **x86**, and **Debug** or **Release**.
3. Build the project **openlrr**, which should automatically output `openlrr.dll` *(or* `openlrr-d.dll` *for Debug configuration)* to the `<project>/bin` folder.


## Running

### Preparing the executable

For Windows 7 or below, see [this Guide][Guide_Windowed] instead, as preparation is a bit more involved.

1. Right click **Properties** on `OpenLRR.exe` in the `<project>/bin/` folder.
2. Go to the **Compatibility** tab.
3. Under Settings, check **Reduced color mode**.
4. Select **16-bit color** from the dropdown below the checkbox.
5. Repeat these steps for `OpenLRR-d.exe`.

### Running from executable
Launch `OpenLRR.exe` or `OpenLRR-d.exe` from the `<project>/bin/` folder.

### Running in VS debugger
1. Right click **Properties** for the **openlrr** project in VS 2019.
2. In the **Debugging** tab, change the following settings:
    1. **Command:** `$(TargetDir)OpenLRR.exe`
       *(or* `$(TargetDir)OpenLRR-d.exe` *for Debug configurations)*
    2. (Optional) **Command Arguments:** *(fill out with whatever arguments you need)*
    3. **Working Directory:** `$(TargetDir)`
    4. **Debugger Type:** Native Only
3. Save and close the properties, then press **Start Debugging** or <kbd>F5</kbd>.



<!-- REFERENCES -->

[Guide_Master]: <https://rockraidersunited.com/guides/your-master-guide-to-get-lrr-to-run-r12/>  "Your Master Guide to get LRR to run"
[Guide_dgVoodoo]: <https://rockraidersunited.com/guides/run-lego-rock-raiders-with-dgvoodoo-r7/> "Run LEGO Rock Raiders with dgVoodoo"
[Guide_DDrawCompat]: <https://rockraidersunited.com/guides/run-lego-rock-raiders-with-dgvoodoo-r7/page/11/?tab=comments#comment-250> "Run LEGO Rock Raiders with DDrawCompat (comment)"
[Guide_Windowed]: <https://rockraidersunited.com/guides/run-rock-raiders-in-windowed-mode-r3/>   "Run Rock Raiders in Windowed Mode"
[Guide_MusicFix]: <https://rockraidersunited.com/guides/lrr-music-without-cd-fix-r11/>           "Rock Raiders Music without CD Fix"
[Guide_SafeDiscWin10]: <https://rockraidersunited.com/guides/lrr-windows-10-setup-guide-safedisc-version-r4/> "LRR Windows 10 Setup Guide - SafeDisc Version"

[Page_LRRCE]: <https://rockraidersunited.com/topic/8638-rock-raiders-community-edition-v1031/>   "Rock Raiders: Community Edition"
[Page_Cafeteria]: <https://rockraidersunited.com/topic/4521-cafeteria-10-beta-7-launcher-mod-loader-for-lrr/> "Cafeteria - Launcher &amp; Mod Loader for LRR"
[Page_AltInstaller]: <https://github.com/le717/Rock-Raiders-Alternate-Installer>                 "Rock Raiders Alternate Installer"

[DL_Masterpiece]: <https://rockraidersunited.com/files/lego_rock_raiders/resources/lrr-masterpiece-edition-exe-r249/> "LRR Masterpiece Edition Executable"
[DL_D3DRM]: <https://rockraidersunited.com/files/lego_rock_raiders/resources/d3drm-r53/>    "D3DRM DLL"
[DL_dgVoodoo2_55_4]: <https://rockraidersunited.com/files/general-tools/dgvoodoo-2554-r52/> "DgVoodoo 2.55.4"
[DL_dgVoodoo2_53]: <https://rockraidersunited.com/files/general-tools/dgvoodoo-253-r110/>   "DgVoodoo 2.53"
[DL_DDrawCompat]: <https://github.com/narzoul/DDrawCompat/releases>                         "narzoul/DDrawCompat"
[DL_MusicFix]: <https://rockraidersunited.com/files/lego_rock_raiders/resources/lrr-music-fix-v11-r258/>     "Rock Raiders Music Fix (v1.1)"
[DL_AVI]: <https://rockraidersunited.com/files/lego_rock_raiders/resources/rock-raiders-avi-cutscenes-r296/> "Rock Raiders AVI Cutscenes"
[DL_Sounds]: <https://rockraidersunited.com/files/lego_rock_raiders/resources/atmosdel-and-statswav-r323/>   "Atmosdel and Stats.wav"
[DL_AltInstaller]: <https://github.com/le717/Rock-Raiders-Alternate-Installer/releases>     "Rock Raiders Alternate Installer"
[DL_SafeDisc]: <https://rockraidersunited.com/files/misc/safedisc-driver-dll-r109/>         "SafeDisc Driver DLL"

