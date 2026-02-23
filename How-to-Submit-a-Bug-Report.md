Please include any and all relevant information in your bug report as outlined below. We can help figure out how to fix a bug (if it is confirmed to be one) much faster if you follow the directions this page.

## If your report concerns a specific mesh

If the issue is multiple meshes with the same issue, just pick 1 to report on.

If the issue is with a specific mesh in-game, it is important for the bug report to contain the mesh files so we can see what PGPatcher changed in it and analyze the mesh itself. Follow these directions to find both before and after meshes.

1. If you haven't already, install [More Informative Console](https://www.nexusmods.com/skyrimspecialedition/mods/19250)
1. Open the console in-game and click on the relevant object. Confirm you have the right object by looking at the more informative console information on the top left. You can use your scrollwheel to scroll between selections that are close by.
1. Hover over the `Model` field on the top left and press shift
1. Now go to the `Model Path` field on the right, and press shift again
1. On the right will be the full path to the relevant NIF file. **Note this path carefully** - PGPatcher sometimes generates duplicate meshes so this path **may not** be the same as the path of the base mesh.
1. Find the mesh file from the PGPatcher output and attach it in your bug report. If submitting a but report on GitHub, you need to put the file in a zip archive first.
1. Find the base mesh file and attach it in your bug report. This is the mesh in your load order before PGPatcher. The path is the path you found above, except without the `_pgpatcher_dups` folder if it exists.
    1. If using MO2, you can use the data tab on the right side to find from which mod a mesh comes from. Be sure to enable experimental archive parsing in settings so that BSAs are searchable too. If the mesh is in a BSA, you can use something like [BSA Browser](https://www.nexusmods.com/skyrimspecialedition/mods/1756) to extract it.

### Plugins attached to mesh in question

If the record was modified by `PG_X.esp` (where X is any number), please include a screenshot from [sseedit](https://www.nexusmods.com/skyrimspecialedition/mods/164) of the record with all fields expanded so anything that changed is clear. You can find the formid using more informative console by clicking on the relevant object in-game. More informative console will also tell you if the base was last changed by `PG_X.esp` - if it wasn't, no need to send a screenshot.

## For Crash-To-Desktop (CTD) issues of PGPatcher

If PGPatcher itself is crashing, please enable `Debug Logging` and `Trace Logging` under `Processing` in the launcher GUI. Then, after letting it crash again, please make a zip archive of your `logs` folder and include it in your bug report. The `logs` folder is in the same location as `PGPatcher.exe` if installed externally, or in your `overwrite` folder if installed as a mod in Mod Organizer 2.

In addition, try running the patcher with multithreading off to see if it still crashes - this helps devs narrow down the issue.

## For Crash-To-Desktop (CTD) issues of Skyrim

First, validate that PGPatcher is indeed the issue by disabling the output mod and verifying that the crash is not reprucable.

Please generate a crash dump using [this mod](https://www.nexusmods.com/skyrimspecialedition/mods/59818) and include it in your bug report.

## Minimum Reproducible

Sometimes you might be asked to provide a minimum reproducible if the issue cannot be reproduced by PGPatcher developers. In this case you can follow this procedure to find a reproducible as quickly as possible.

You should define a minimum set of mods, if any, that are required to reproduce the bug you are reporting on. We can't hunt through your load orders here. A good technique to finding out which mod is causing the bug is to use the binary search method:

1. Disable half your mods
1. If the bug occurs, disable the other half instead
1. If the bug doesn't occur, re-enable half the mods you had disabled
1. Keep going until you are left with a single mod or a minimum set of mods

Even with a 1000 mod list, this will only require 10 iterations so it is relatively quick to do.