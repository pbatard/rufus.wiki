Release Checklist
-----------------

- [ ] Move this into a gist and reference it on this page
- [ ] Submit a recent build to Coverity and fix issues (Provided that they __STOP__ screwing up their report with defects in components that are explicitly flagged to be ignored, grrrr!!!)
- [ ] Make sure the ChangeLog is up to date, with actual release date
- [ ] Update `Readme.md` if relevant (major new feature, etc.)
- [ ] Commit and tag release
- [ ] (OPTIONAL) Build appx
- [ ] (OPTIONAL) Build ARM version (Would be nice if `upx` worked for ARM executable compression)
- [ ] Limited set of tests with actual release binary
- [ ] Server Upload
- [ ] Symlink portable version
- [ ] Remove/Symlink existing `rufus.exe`
- [ ] Directory index update
- [ ] Git push release commit
- [ ] Update `index.php`
- [ ] Test download links (including latest source tarball)
- [ ] Announce release on reboot.pro and mydigitallife relevant threads (including reboot.pro SW donwload update)
- [ ] Wait ~24 hours and update `Rufus_win.ver`
- [ ] Test automatic update

Post-Release
------------
- [ ] Wait ~1 week and remove any BETA(s)
- [ ] `_chver.sh` to rufus-next