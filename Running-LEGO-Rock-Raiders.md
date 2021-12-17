# Running LEGO Rock Raiders

> **Under construction**

Information on getting a standard copy of LRR to run (without OpenLRR). These instructions are a prerequisite for running OpenLRR.


## Guides

Many guides and walkthroughs already exist to explain the process of setting up LEGO Rock Raiders, so it's recommended to rely on these. The rest of this page lists the basic steps involved, and a files checklist to make sure everything is in place.

* [Your Master Guide to get LRR to run][Guide_Master] (recommended)
* [Run LEGO Rock Raiders with dgVoodoo][Guide_dgVoodoo] -or- [with DDrawCompat][Guide_DDrawCompat]
* [Run Rock Raiders in Windowed Mode][Guide_Windowed]
* [Rock Raiders Music without CD Fix][Guide_MusicFix]
* [Rock Raiders Alternate Installer][Page_AltInstaller]
* [LRR Windows 10 Setup Guide - SafeDisc Version][Guide_SafeDiscWin10] (not recommended)

<!--* [Run LEGO Rock Raiders with DDrawCompat][Guide_DDrawCompat]-->


***

## Outline of Steps

### Setup

1. **Installation**
    1. CD and CD Drive, or ISO file (see required files)
    2. (Optional) Alternate Installer - [download][DL_AltInstaller]
    3. (Recommended) Move install folder out of Program Files
    4. (Recommended) Backup install folder

2. **Get Executable**
    * LRR Masterpiece Edition Executable - [download][DL_Masterpiece]
    * SafeDisc DRM Drivers - (not recommended) [guide][Guide_SafeDiscWin10], [download][DL_SafeDisc]
    * Skip this step if `LegoRR.icd` is `0 KB` in size

3. **D3DRM missing dll**
    * D3DRM.DLL - [download][DL_D3DRM]

4. **DirectDraw lag fix**
    * dgVoodoo - [guide][Guide_dgVoodoo], [download v2.55.4][DL_dgVoodoo2_55_4], [download v2.53][DL_dgVoodoo2_53]
    * DDrawCompat - [guide][Guide_DDrawCompat], [download][DL_DDrawCompat]

5. **Run without CD**            
    1. Copy AVI files from `<CD>/Data/AVI/` to `<install>/Data/AVI/` -or- [download avi][DL_AVI]
    2. Copy WAV files from `<CD>/Data/Sounds/Streamed/` to `<install>/Data/Sounds/Streamed/` -or- [download sounds][DL_Sounds]
    3. (Optional) Music without CD Fix - [guide][Guide_MusicFix], [download][DL_MusicFix]

### Running


1. **Compatibility**
    1. Right click **Properties** on the game executable (`LegoRR.exe`, `LegoRRCE.exe`, `OpenLRR.exe`, or `OpenLRR-d.exe`).
    2. Go to the **Compatibility** tab.
    3. Under Settings, check **Reduced color mode**.
    4. Select **16-bit color** from the dropdown below the checkbox.
    5. (Optional) Check **Run this program as an administrator**.
    6. Re-apply whenever the exe (or folder) is moved or renamed.
    7. (Windows &le;7) See [this Guide][Guide_Windowed] for steps on Windows 7 and below

2. **Running**
    1. Launch directly from the executable (`LegoRR.exe`) rather than the shortcuts created on the Desktop

<!--
1. **Executable compatibility**  <kbd>Step #3</kbd>
    1. (Windows 8,10) Reduced color mode: 16-bit color
    2. (Optional) Run this program as an administrator
    3. Re-apply whenever the exe (or folder) is moved or renamed
    4. (Windows &le;7) See [this Guide][Guide_Windowed] for steps on Windows 7 and below
-->


## Files checklist

A checklist for files expected in the install folder to ensure you have everything you need.

<!--&#9679;-->

**Legend:** <kbd>&check;</kbd> Required, <kbd>&#9673;</kbd> Recommended choice, <kbd>&cir;</kbd> Unrecommended choice, <kbd>&nbsp;</kbd> Optional


|Files| |About / Source|
|:----|-|:----|
|`Data/`<br>`LegoRR0.wad`<br>`LegoRR1.wad`|&check;|Game data<br><sup>[install folder]</sup>|
|`LegoRR.exe`<br>`LegoRR.icd`|&cir;|Game exe (Vanilla/DRM)<br><sup>[install folder]</sup>|
|`LegoRR.exe`|&#9673;|Game exe (Masterpiece Edition)<br><sup>[download][DL_Masterpiece]</sup>|
|`LegoRRCE.exe`<br>`lrrce.dll`|&cir;|Game exe (Community Edition)<br><sup>[info][Page_LRRCE]</sup>|
|`openlrr.dll`<br>`OpenLRR.exe`|&#9673;|Game exe (OpenLRR release)<br><sup>[requires build]</sup>|
|`openlrr-d.dll`<br>`OpenLRR-d.exe`|&cir;|Game exe (OpenLRR debug)<br><sup>[requires build]</sup>|
|`D3DRM.dll`|&check;|D3DRM missing dll<br><sup>[download][DL_D3DRM]</sup>|
|`D3D8.dll`<br>`D3DImm.dll`<br>`DDraw.dll`<br>`dgVoodoo.conf`<br>`dgVoodooCpl.exe`|&#9673;|DirectDraw lag fix (dgVoodoo)<br><sup>[guide][Guide_dgVoodoo], [download v2.55.4][DL_dgVoodoo2_55_4], [download v2.53][DL_dgVoodoo2_53]</sup>|
|`ddraw.dll`|&cir;|DirectDraw lag fix (DDrawCompat)<br><sup>[guide][Guide_DDrawCompat], [download][DL_DDrawCompat]</sup>|
|`Data/AVI/`<br>`Data/Sounds/Streamed/Atmosdel.wav`<br>`Data/Sounds/Streamed/stats.wav`| |Run without CD<br><sup>[CD/ISO], [download avi][DL_AVI], [download sounds][DL_Sounds]</sup>|
|`Music/`<br>`libogg-0.dll`<br>`libvorbis-0.dll`<br>`libvorbisfile-3.dll`<br>`winmm.dll`| |Music without CD fix<br><sup>[guide][Guide_MusicFix], [download][DL_MusicFix]</sup>|


### Other files

Tools that are not required to run LRR.

|Files|Usage|
|:----|:----|
|`Cafeteria/`<br>`DataSource/`<br>`Mods/`<br>`Cafeteria.exe`<br>`FontAwesome.Sharp.dll`|[Cafeteria mod loader][Page_Cafeteria]|
|`CLGen.dat`<br>`CLGen.exe`|Command-line generator (add default options when running LRR)|


<!--
***

### Links

#### Enhancements

* [Rock Raiders: Community Edition][Page_LRRCE]
* [Cafeteria - Launcher &amp; Mod Loader for LRR][Page_Cafeteria]

#### Downloads

* [LRR Masterpiece Edition Executable][DL_Masterpiece]
* [D3DRM DLL][DL_D3DRM]
* [DgVoodoo 2.55.4][DL_dgVoodoo2_55_4]
* [DgVoodoo 2.53][DL_dgVoodoo2_53]
* [Rock Raiders Music Fix][DL_MusicFix]
* [Rock Raiders Alternate Installer][DL_AltInstaller]
-->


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

