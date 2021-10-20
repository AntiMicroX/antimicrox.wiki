We use [Github Changelog Generator](https://github.com/github-changelog-generator/github-changelog-generator), set it up with a Github API key in environment variable.

At release:
- Open a branch/PR
- Run `github_changelog_generator --future-release x.x.x`
- Update [version](https://github.com/AntiMicroX/antimicrox/blob/23293ef39ea9e7bae9191df1fda2f33c96f8d895/CMakeLists.txt#L68-L70) in `CMakeLists.txt`
- add version to file `other/appdata/io.github.antimicrox.antimicrox.appdata.xml.in` (check for `<releases>`)
- Merge as `chore(release): x.x.x`
- Create tag & release
- Go to the Flathub repo and update [tag & commit ID](https://github.com/flathub/io.github.antimicrox.antimicrox/blob/aef50ffe961466e5c0c5b35922fa9a4d1ab103ce/io.github.antimicrox.antimicrox.yml#L24-L25)
- After release, update RPM/DEB packages etc.