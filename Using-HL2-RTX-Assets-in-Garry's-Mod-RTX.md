1. Download [`dxvk-remix`](https://github.com/NVIDIAGameWorks/dxvk-remix/)

<img width="751" alt="image" src="https://github.com/user-attachments/assets/a9c1bf6b-c8b5-40b2-927f-111b8cd658b0" />

2. Extract it somewhere, go inside `dxvk-remix-main` and open `packman-external.xml` in a text editor

3. Change `<package name="rtx-remix-rtxio" version="4" />` to `<package name="rtx-remix-rtxio" version="6" />` and then save

<img width="591" alt="image" src="https://github.com/user-attachments/assets/7f1649a0-4fca-43c1-b5bf-2178618491e7" />

4. Go inside `dxvk-remix-main/scripts-common`, double click `update-deps.cmd` and wait for the deps to finish downloading

5. Go inside `dxvk-remix-main/external/rtxio/bin` and open a cmd or powershell window there

6. Run `RtxIoResourceExtractor.exe` inside the cmd/powershell with these commandline arguments:

 `.\RtxIoResourceExtractor.exe "D:\SteamLibrary\steamapps\common\Half-Life 2 RTX\rtx-remix\mods\hl2rtx\mod_01.pkg --force -o .\out`

- 1. you need to create the `out` folder in the same directory as the rtxio tools
- 2. Change the path to your actual hl2rtx path. 
- 3. Each time you run the command, increment `mod_01.pkg` up a number until you hit `mod_11.pkg`

7. Copy everything inside `.\out` to `Half-Life 2 RTX\rtx-remix\mods\hl2rtx\` and overwrite when asked.

8. Copy the `D:\SteamLibrary\steamapps\common\Half-Life 2 RTX\rtx-remix\mods\hl2rtx` folder to `GarrysModRTX\rtx-remix\mods`

9. Open `GarrysModRTX\rtx.conf` and add `rtx.useObsoleteHashOnTextureUpload = True` and save the file (THIS WILL BREAK HASHES FOR OTHER MODS, BEWARE)

10. Profit.