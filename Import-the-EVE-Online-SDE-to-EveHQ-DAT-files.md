Before you can run EveHQ built from sources you need to create the cache, compiled together data from the SDE.

1. Build the solution ```EveHQ.sln``` and start ```EveHQ.CacheCreator.exe``` from within Visual Studio (it helps for debugging if you have some crash during the step #4).
2. Pick the YAML-files and the eve.db file. After the first successive run the Cache Creator will remember the location of those files. So it's helpful to keep the place where you are extracting downloaded SDE files.
3. Click "Check SQL Database".
4. Click "Generate all cache files". This may take a while.

If you get any error during the last two points, either some SDE file is missing. Recheck it or the CacheCreator crash because of the new data, you will need to debug it and find out what's happening.

Once the process has been running without errors, you can start EveHQ, it will use the new generated cache files. You can just press F5 in Visual Studio.

If you used EveHQ on this computer before, after starting it from within Visual Studio you will present with your saved characters data.

You need to repeat this process after each update of SDE.