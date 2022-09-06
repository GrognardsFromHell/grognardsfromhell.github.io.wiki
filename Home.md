## Making a release  
Tag a commit as v1.0.XXX and push to origin. This triggers the AppVeyor release script, which will prepare a release to Github.  
Afterwards, you need to update the RELEASES file on this repository to let the auto-updater know about the latest release. The RELEASES file is auto-generated as part of the AppVeyor artifacts.

Open GitShell<br>
git tag v1.0.X<br>
git push origin v1.0.X

Appveyor: Use TemplePlus Nightly!!!!<br>
https://ci.appveyor.com/project/templeplus/templeplus<br>

Update RELEASES file here:<br>
https://github.com/GrognardsFromHell/grognardsfromhell.github.io/tree/master/update-feeds/stable<br>

## To clear release: (in case of some foul up)
git tag -d v1.0.XX - removes local tag<br>
git push origin :refs/tags/v1.0.XX - removes remote tag<br>
Delete from appveyor history (otherwise it won't overwrite)<br>
Delete from GitHub Releases