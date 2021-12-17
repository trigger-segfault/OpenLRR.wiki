# Running LEGO Rock Raiders

> **Under construction**

Information on getting a standard copy of LRR to run (without OpenLRR). However, these instructions are also required for running OpenLRR.

## Files checklist

The following are groups of files to expect when running LRR. This section acts as a checklist to ensure you have everything you need. But it's highly recommended to follow the [Master Guide]() when setting everything up for the first time.

<!--&#9679;-->

|Files| |About / Source|
|:----|-|:----|
|`Data/`<br>`LegoRR0.wad`<br>`LegoRR1.wad`|&check;|Game data<br><sup> [install folder] </sup>|
| | |**Game exe** |
|`LegoRR.exe`<br>`LegoRR.icd`|&cir;|Game exe (Vanilla/DRM)<br><sup> [install folder] </sup>|
|`LegoRR.exe`|&#9673;|Game exe (Masterpiece Edition)<br><sup> [download](https://rockraidersunited.com/files/lego_rock_raiders/resources/lrr-masterpiece-edition-exe-r249/) </sup>|
|`LegoRRCE.exe`<br>`lrrce.dll`|&cir;|Game exe (Community Edition)<br><sup> [download](https://rockraidersunited.com/topic/8638-rock-raiders-community-edition-v1031/) </sup>|
|`openlrr.dll`<br>`OpenLRR.exe`|&#9673;|Game exe (OpenLRR release)<br><sup> [requires build] </sup>|
|`openlrr-d.dll`<br>`OpenLRR-d.exe`|&cir;|Game exe (OpenLRR debug)<br><sup> [requires build] </sup>|
| | | |
|`D3DRM.dll`|&check;|D3DRM missing dll<br><sup> [download](https://rockraidersunited.com/files/lego_rock_raiders/resources/d3drm-r53/) </sup>|
| | |**DirectDraw speed fix**|
|`D3D8.dll`<br>`D3DImm.dll`<br>`DDraw.dll`<br>`dgVoodoo.conf`<br>`dgVoodooCpl.exe`|&#9673;|DirectDraw speed fix (dgVoodoo)<br><sup> [guide](https://rockraidersunited.com/guides/run-lego-rock-raiders-with-dgvoodoo-r7/), [download v2.55.4](https://rockraidersunited.com/files/general-tools/dgvoodoo-2554-r52/), [download v2.53](https://rockraidersunited.com/files/general-tools/dgvoodoo-253-r110/) </sup>|
|`ddraw.dll`|&cir;|DirectDraw speed fix (DDrawCompat)|
| | | |
|`Data/AVI/`<br>`Data/Sounds/Streamed/Atmosdel.wav`<br>`Data/Sounds/Streamed/stats.wav`| |Running without CD<br><sup> [CD/ISO] </sup>|
|`Music/`<br>`libogg-0.dll`<br>`libvorbis-0.dll`<br>`libvorbisfile-3.dll`<br>`winmm.dll`| |Music without CD fix<br><sup> [guide](https://rockraidersunited.com/guides/lrr-music-without-cd-fix-r11/), [download](https://rockraidersunited.com/files/lego_rock_raiders/resources/lrr-music-fix-v11-r258/) </sup>|

|Files|Usage|
|:----|:----|
|`Cafeteria/`<br>`DataSource/`<br>`Mods/`<br>`Cafeteria.exe`<br>`FontAwesome.Sharp.dll`|[Cafeteria mod loader](https://rockraidersunited.com/topic/4521-cafeteria-10-beta-7-launcher-mod-loader-for-lrr/)|
|`CLGen.dat`<br>`CLGen.exe`|Command-line generator (add default options when running LRR)|

<!--

|`LegoRR.exe`<br>`LegoRRCE.exe`, `lrrce.dll`<br>`OpenLRR.exe`, `openlrr.dll`|Vanilla executable<br>Community Edition<br>OpenLRR release build|
-->

## Outline of Steps

1. Installation              <kbd>Step #0</kbd><kbd>Step #1</kbd>
    1. CD and CD Drive, or ISO file (see required files)
    2. (Optional) Alternate Installer - [Download](https://github.com/le717/Rock-Raiders-Alternate-Installer/releases)
    3. (Recommended) Move install folder out of Program Files
    4. (Recommended) Backup install folder
2. Executable                <kbd>Step #2</kbd>
    * A) LRR Masterpiece Edition Executable - [Download](https://rockraidersunited.com/files/lego_rock_raiders/resources/d3drm-r53/)
    * B) SafeDisc DRM Drivers - (not recommended)
    * Skip this step if `LegoRR.icd` is `0 KB` in size
3. Executable compatibility  <kbd>Step #3</kbd>
    1. Reduced color mode: 16-bit color
    2. (Optional) Run this program as an administrator
    3. Re-apply whenever the exe (or folder) is moved or renamed.
4. D3DRM missing dll         <kbd>Step #3</kbd>
    * D3DRM.DLL - [Download](https://rockraidersunited.com/files/lego_rock_raiders/resources/d3drm-r53/)
5. DirectDraw speed fix      <kbd>Step #4</kbd>
    * A) dgVoodoo - [Guide](https://rockraidersunited.com/guides/run-lego-rock-raiders-with-dgvoodoo-r7/), [Download v2.55.4](https://rockraidersunited.com/files/general-tools/dgvoodoo-2554-r52/), [Download v2.53](https://rockraidersunited.com/files/general-tools/dgvoodoo-253-r110/)
    * B) DDrawCompat
6. Run without CD            
    1. Copy AVI files from `<CD>/Data/AVI/` to `<install>/Data/AVI/`
    2. (Optional) Music without CD Fix - [Guide](https://rockraidersunited.com/guides/lrr-music-without-cd-fix-r11/), [Download](https://rockraidersunited.com/files/lego_rock_raiders/resources/lrr-music-fix-v11-r258/)

### Preparing the executable
1. Right click **Properties** on the game executable (`LegoRR.exe`, `LegoRRCE.exe`, `OpenLRR.exe`, or `OpenLRR-d.exe`).
2. Go to the **Compatibility** tab.
3. Under Settings, check **Reduced color mode**.
4. Select **16-bit color** from the dropdown below the checkbox.

***

### Required files

#### Game data
* `Data/` folder
* `Data/AVI` folder - (Running without CD)
* `Music/` folder - (Music without CD Fix)
* `LegoRR0.wad`
* `LegoRR1.wad`

#### Game executable
* `LegoRR.exe` - (vanilla)
* `LegoRRCE.exe` - (Community Edition)
* `lrrce.dll` - (Community Edition)
* `openlrr.dll` - (OpenLRR release builds)
* `OpenLRR.exe` - (OpenLRR release builds)
* `openlrr-d.dll` - (OpenLRR debug builds)
* `OpenLRR-d.exe` - (OpenLRR debug builds)

#### Compatibility
* `D3DRM.dll`
* `dgVoodoo.conf`
* `dgVoodooCpl.exe`
* `D3D8.dll`
* `D3DImm.dll`
* `DDraw.dll`

<table>
<thead><tr><th>Files</th><th>Notes</th></tr></thead>
<tbody>
</tbody>
</table>



<!--
3. It's recommended to run the game in a folder that *isn't* Program Files (filesystem permissions may cause issues with the game there).
-->

## Base game installation

### Links

#### Guides

* [Your Master Guide to get LRR to run](https://rockraidersunited.com/guides/your-master-guide-to-get-lrr-to-run-r12/)
* [Rock Raiders Music without CD Fix](https://rockraidersunited.com/guides/lrr-music-without-cd-fix-r11/)
* [Run LEGO Rock Raiders with dgVoodoo](https://rockraidersunited.com/guides/run-lego-rock-raiders-with-dgvoodoo-r7/)
* [Run Rock Raiders in Windowed Mode](https://rockraidersunited.com/guides/run-rock-raiders-in-windowed-mode-r3/)

#### Enhancements

* [Rock Raiders: Community Edition](https://rockraidersunited.com/topic/8638-rock-raiders-community-edition-v1031/)
* [Cafeteria - Launcher &amp; Mod Loader for LRR](https://rockraidersunited.com/topic/4521-cafeteria-10-beta-7-launcher-mod-loader-for-lrr/)

#### Downloads

* [LRR Masterpiece Edition Executable](https://rockraidersunited.com/files/lego_rock_raiders/resources/lrr-masterpiece-edition-exe-r249/)
* [D3DRM DLL](https://rockraidersunited.com/files/lego_rock_raiders/resources/d3drm-r53/)
* [DgVoodoo 2.55.4](https://rockraidersunited.com/files/general-tools/dgvoodoo-2554-r52/)
* [DgVoodoo 2.53](https://rockraidersunited.com/files/general-tools/dgvoodoo-253-r110/)
* [Rock Raiders Music Fix](https://rockraidersunited.com/files/lego_rock_raiders/resources/lrr-music-fix-v11-r258/)
* [Rock Raiders Alternate Installer](https://github.com/le717/Rock-Raiders-Alternate-Installer/releases)