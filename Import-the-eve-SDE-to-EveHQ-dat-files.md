* Build the project and start EveHQ CacheCreator.
* Pick the Yaml files and the eve.db file
* Click "Check SQL Database"
* Click "Generate all cache files", this may take a while

If you get any error during the last two points, either some sde file miss, recheck it or the CacheCreator crash because of the new data, you will need to debug it and find out what's happening.

Once the process has been running without errors, you can start EveHQ, it will use the new generated cache files