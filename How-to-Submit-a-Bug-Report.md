### PG Logs

Please generate trace logging by adding `-vv` to your launch options for `ParallaxGen.exe` and regenerating your output. **You should do this for every type of bug report**. Then, in the same location as `ParallaxGen.exe` there will be a `logs` folder. Please zip up that entire log folder and include it alongside any other relevant information such as screenshots when you file your bug report.

Launch Options in MO2:

![image](https://github.com/user-attachments/assets/ab1baf4f-31fd-478a-b332-8996ad23a826)

Launcher Options in Vortex:

![image](https://github.com/user-attachments/assets/69837e54-af8a-4e73-8d6b-109c63bff4c8)

### Is the issue a Crash-To-Desktop (CTD) of ParallaxGen?

If yes, make sure to attach the crash dump that should have generated in the log folder to your bug report.

### Is the issue a Crash-To-Desktop (CTD) IN-GAME?

If yes, then please generate a crash dump using [this mod](https://www.nexusmods.com/skyrimspecialedition/mods/59818). Open the crash log and search for any reference to `.nif`. It may take a few crashes for a relevant `.nif` entry to show up in the crash dump. If you can find the model (`.nif` file) in the crash dump, please submit a bug report [here](https://github.com/hakasapl/ParallaxGen/issues) with both the crash log and any models that are referenced in the crash dump. CTDs are almost never user-error and most likely would need to be investigated by PG authors. There is no need to continue this guide if this is the case.

### Mesh Identification

If the issue is with a specific mesh in-game, it is important to note which mesh it is in your bug report. You can find this information using the mod [More Informative Console](https://www.nexusmods.com/skyrimspecialedition/mods/19250). When you click on an object in-game it will tell you the mesh in the top left corner. Please include this mesh file from the PG output if it exists in your bug report.

### Plugin

Please also include the output `ParallaxGen.esp` file in your bug report