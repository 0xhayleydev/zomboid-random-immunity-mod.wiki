This page serves as a guide of how to test the mod most easily within Project Zomboid.

1. Clone the repository
2. Open Powershell as Administrator, and run `New-Item -ItemType SymbolicLink -Path "$env:USERPROFILE\Zomboid\mods\random-immunity" -Value "<repo-location>\random-immunity\"`
3. Open Zomboid and you can test

Doing this via a Symlink means that things do not need to be manually copied from your git repo to the Zomboid Mods folder. It makes it a lot easier to maintain the mod from a single location.