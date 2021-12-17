# Running LEGO Rock Raiders

> **Under construction**

Information on getting a standard copy of LRR to run (without OpenLRR). These instructions are also required for running OpenLRR.

|Files| |Usage|
|:----|-|:----|
|`Data/`<br>`LegoRR0.wad`<br>`LegoRR1.wad`|&check;|Game data|
| | |**Game exe** |
|`LegoRR.exe`|&#9679;|Game exe (Vanilla)|
|`LegoRR.icd`|&#9673;|Game exe (Vanilla DRM)|
|`LegoRRCE.exe`<br>`lrrce.dll`|&#9679;|Game exe (Community Edition)|
|`openlrr.dll`<br>`OpenLRR.exe`|&#9679;|Game exe (OpenLRR release)|
|`openlrr-d.dll`<br>`OpenLRR-d.exe`|&#9679;|Game exe (OpenLRR debug)|
| | | |
|`D3DRM.dll`|&check;|Missing dll|
| | |**DirectDraw speed fix**|
|`D3D8.dll`<br>`D3DImm.dll`<br>`DDraw.dll`<br>`dgVoodoo.conf`<br>`dgVoodooCpl.exe`|&cir;|DirectDraw speed fix<br>(dgVoodoo)|
|`ddraw.dll`|&cir;|DirectDraw speed fix<br>(DDrawCompat)|
| | | |
|`Data/AVI/`<br>`Data/Sounds/Streamed/`| |Running without CD|
|`Music/`<br>`libogg-0.dll`<br>`libvorbis-0.dll`<br>`libvorbisfile-3.dll`<br>`winmm.dll`| |Music without CD fix|

|Files|Usage|
|:----|:----|
|`Cafeteria/`<br>`DataSource/`<br>`Mods/`<br>`Cafeteria.exe`<br>`FontAwesome.Sharp.dll`|Cafeteria mod manager|
|`CLGen.dat`<br>`CLGen.exe`|Command-line generator (add default options when running LRR)|

<!--

|`LegoRR.exe`<br>`LegoRRCE.exe`, `lrrce.dll`<br>`OpenLRR.exe`, `openlrr.dll`|Vanilla executable<br>Community Edition<br>OpenLRR release build|
-->

## Outline of Steps

1. Installation
    1. CD and CD Drive, or ISO file (see required files)
    2. (Optional) Alternative Installer - [Download](https://github.com/le717/Rock-Raiders-Alternate-Installer/releases)
    3. (Recommended) Move install folder out of Program Files
    4. (Recommended) Backup install folder
2. Get Executable
    * A) LRR Masterpiece Edition Executable - [Download](https://rockraidersunited.com/files/lego_rock_raiders/resources/d3drm-r53/)
    * B) SafeDisc DRM Drivers - (not recommended)
    * Skip this step if `LegoRR.icd` is `0 KB` in size
3. Executable compatibility
    1. 16-bit color
    2. (Optional) Run this program as an administrator
    3. Re-apply whenever the exe (or folder) is moved or renamed.
4. D3DRM missing
    * Direct3DRM DLL - [Download](https://rockraidersunited.com/files/lego_rock_raiders/resources/d3drm-r53/)
5. DirectDraw speed fix
    * A) dgVoodoo - [Guide](https://rockraidersunited.com/guides/run-lego-rock-raiders-with-dgvoodoo-r7/), [Download v2.55.4](https://rockraidersunited.com/files/general-tools/dgvoodoo-2554-r52/), [Download v2.53](https://rockraidersunited.com/files/general-tools/dgvoodoo-253-r110/)
    * B) DDrawCompat
6. Run without CD
    1. Copy AVI files from `<CD>\Data\AVI` to `<install>\Data\AVI`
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

* [Your Master Guide to get LRR to run](https://rockraidersunited.com/guides/your-master-guide-to-get-lrr-to-run-r12/)
* [Rock Raiders Music without CD Fix](https://rockraidersunited.com/guides/lrr-music-without-cd-fix-r11/)
* [Run LEGO Rock Raiders with dgVoodoo](https://rockraidersunited.com/guides/run-lego-rock-raiders-with-dgvoodoo-r7/)