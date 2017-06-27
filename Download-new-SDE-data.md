SDE stands for Static Data Export. It is the data CCP publish to third party developers.

The SDE as we will use it is comprised of 3 .yaml files and a sqlite DB.

This sqlite DB can be downloaded from Steve Ronuken's sde conversions, hosted on his 'fuzzwork' site.
Head to https://www.fuzzwork.co.uk/dump/latest and pick the eve.db file.

The yaml files come from the CCP SDE export, available at https://developers.eveonline.com/resource/resources.
Download the file with the following format: sde-YYYYMMDD-TRANQUILITY.zip".

You must extract both files

You will later open and query the eve.db.
Get the following files from sde-XXXXXXX-TRANQUILITY/sde/fsd :
* certificates.yaml
* iconIDs.yaml
* typeIDs.yaml

Save them somewhere with the eve.db file, we will need it to build EveHQ cache. Other sde files are not used for EveHQ.