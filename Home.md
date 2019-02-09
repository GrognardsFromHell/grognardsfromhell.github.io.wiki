Welcome to the grognardsfromhell.github.io wiki!

GitShell<br>
git tag v1.0.X<br>
git push origin v1.0.X

Appveyor: TemplePlus Nightly!!!!

## To clear release:
git tag -d v1.0.XX - removes local tag<br>
git push origin :refs/tags/v1.0.XX - removes remote tag<br>
Delete from appveyor history (otherwise it won't overwrite)<br>
Delete from GitHub Releases