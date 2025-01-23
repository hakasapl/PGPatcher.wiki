Please include any and all relevant information in your bug report as outlined below. We can help figure out how to fix a bug (if it is confirmed to be one) much faster if you follow this page.

## Verification

1. Make sure ParallaxGen is the **last thing in your loose file order and plugin order** except for dyndolod/texgen.
1. Make sure the issue you are experiencing is actually due to ParallaxGen by disabling the PG output and checking if it still happens or not.

## Minimum Reproducible

You should define a minimum set of mods, if any, that are required to reproduce the bug you are reporting on. We can't hunt through your load orders here. A good technique to finding out which mod is causing the bug is to use the binary search method:

1. Disable half your mods
1. If the bug occurs, disable the other half instead
1. If the bug doesn't occur, re-enable half the mods you had disabled
1. Keep going until you are left with a single mod or a minimum set of mods

Even with a 1000 mod list, this will only require 10 iterations so it is relatively quick to do.

## Logs

Please generate trace logging by adding `-vv` to your launch options for `ParallaxGen.exe` and regenerating your output. **Prior to starting patching disable `Multithreading` under advanced options.** Sometimes multithreading causes confusion about what is actually relevant in the trace logs. Then, in the same location as `ParallaxGen.exe` there will be a `log` folder. Please zip up that entire log folder and include it alongside any other relevant information such as screenshots when you file your bug report.

Launch Options in MO2:

![image](https://github.com/user-attachments/assets/ab1baf4f-31fd-478a-b332-8996ad23a826)

Launcher Options in Vortex:

![image](https://github.com/user-attachments/assets/69837e54-af8a-4e73-8d6b-109c63bff4c8)

## For Crash-To-Desktop (CTD) issues of ParallaxGen

If yes, make sure to attach the crash dump that should have generated in the log folder to your bug report.

## For Crash-To-Desktop (CTD) issues IN-GAME caused by ParallaxGen

First, validate that ParallaxGen is indeed the issue by disabling the output mod and verifying that the issue no longer occurs in-game.

Please generate a crash dump using [this mod](https://www.nexusmods.com/skyrimspecialedition/mods/59818). Open the crash log and search for any reference to `.nif`. It may take a few crashes for a relevant `.nif` entry to show up in the crash dump. If you can find the model (`.nif` file) in the crash dump, please submit a bug report [here](https://github.com/hakasapl/ParallaxGen/issues) with both the crash log and any models that are referenced in the crash dump. CTDs are almost never user-error and most likely would need to be investigated by PG authors. There is no need to continue this guide if this is the case.

## Mesh Identification

If the issue is with a specific mesh in-game, it is important to note which mesh it is in your bug report. You can find this information using the mod [More Informative Console](https://www.nexusmods.com/skyrimspecialedition/mods/19250). When you click on an object in-game it will tell you the mesh in the top left corner. Please include this mesh file from the PG output if it exists in your bug report.