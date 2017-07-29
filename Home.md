## Welcome to the EveHQ Wiki!

[**Release notes**](https://github.com/EveHQ-Team/EveHQ/wiki/Release-notes)

You will find here all information we can provide about EveHQ development.

### How to handle a "simple" EVE Online update
- Check out the patch note and write down every change that require attention. (Bonuses, mechanic changes, names).
- [Download latest SDE data](https://github.com/EveHQ-Team/EveHQ/wiki/Download-new-SDE-data).
- Update effects.csv, [ShipBonuses.csv](https://github.com/Slivo-fr/EveHQ/wiki/ShipBonuses-CSV-file) \([Ship bonuses new explanation](https://github.com/EveHQ-Team/EveHQ/wiki/Understanding-of-Ship-bonuses-CSV-file-updating)\) or ShipModeBonuses to match related changes.
- Edit ModuleChanges.csv if some module has their name changed.
- [Import the EVE Online SDE to EveHQ DAT files](https://github.com/EveHQ-Team/EveHQ/wiki/Import-the-EVE-Online-SDE-to-EveHQ-DAT-files).
- Update Eve the EveHQ assembly with the correct version and date.
- Build EveHQ.
- [Make an installer with the new binaries](https://github.com/Slivo-fr/EveHQ/wiki/Building-an-installer-for-EveHQ).
- Upload the installer on the web server.
- Change the _evehqupdate.xml file to mach current release version.
- Upload the _evehqupdate.xml file to the web server.