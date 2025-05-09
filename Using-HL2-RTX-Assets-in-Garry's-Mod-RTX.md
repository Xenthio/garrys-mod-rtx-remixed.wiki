## FAQ
### Why can't I just mount Half-Life 2: RTX in the launcher without doing this?
RTX Remix currently has a bug where it will not mount any RTX IO mods when other normal mods are present. As a result all assets are a blank material when loading into a map. This may get fixed by NVIDIA in the future.

### I followed the guide but some maps still have grey textures!
The Half-Life 2: RTX demo has a lot of replacements outside of the demo chapters without any assets, leading to grey textures. This might be fixable with a script to remove the broken replacements. 

## Installation
1. Download [`dxvk-remix`](https://github.com/NVIDIAGameWorks/dxvk-remix/)

<img width="751" alt="image" src="https://github.com/user-attachments/assets/a9c1bf6b-c8b5-40b2-927f-111b8cd658b0" />

2. Extract it somewhere, go inside `dxvk-remix-main/scripts-common`, double click `update-deps.cmd` and wait for the deps to finish downloading

3. Go inside `dxvk-remix-main/external/rtxio/bin` and open a cmd or powershell window there

4. Run `RtxIoResourceExtractor.exe` inside the cmd/powershell with these commandline arguments:

 `.\RtxIoResourceExtractor.exe "D:\SteamLibrary\steamapps\common\Half-Life 2 RTX\rtx-remix\mods\hl2rtx\mod_00.pkg" --force -o .\out`

- 1. you need to create the `out` folder in the same directory as the rtxio tools
- 2. Change the `D:\SteamLibrary\steamapps\common\Half-Life 2 RTX\rtx-remix\mods\hl2rtx\mod_00.pkg` path to your actual HL2 RTX install path. 
- 3. Each time you run the command, increment `mod_00.pkg` up a number until you hit `mod_14.pkg`

5. Copy everything inside `.\out` to `Half-Life 2 RTX\rtx-remix\mods\hl2rtx\` and overwrite when asked.
<img width="905" alt="image" src="https://github.com/user-attachments/assets/cea7cbb4-5426-4b4c-b4fd-062dff02e4dc" />

6. Delete the `mod_*.pkg` files after the copy is finished

7. Mount Half-Life 2: RTX in the Garry's Mod RTX Launcher