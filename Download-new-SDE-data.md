SDE stands for Static Data Export. It is the data CCP publish to third party developers. The SDE as we will use it is comprised of YAML-files and a SQLite DB.

This sqlite DB can be downloaded from Steve Ronuken's sde conversions, hosted on his ['fuzzwork' site](https://www.fuzzwork.co.uk/dump/latest/).

The YAML-files come from the CCP SDE export, available at https://developers.eveonline.com/resource/resources.

1. Download [eve.db.bz2](https://www.fuzzwork.co.uk/dump/latest/eve.db.bz2)-file. [Folder itself](https://www.fuzzwork.co.uk/dump/latest/)
2. Extract just downloaded ```eve.db.bz2```-file into a new folder ```cache``` (any name will work).
3. Download the latest ```sde-YYYYMMDD-TRANQUILITY.zip``` file from https://developers.eveonline.com/resource/resources
4. Extract the following files from ```sde/fsd``` ```sde-YYYYMMDD-TRANQUILITY.zip``` file into ```cache``` folder:
    * certificates.yaml
    * iconIDs.yaml
    * typeIDs.yaml

Other SDE files are not used for EveHQ.