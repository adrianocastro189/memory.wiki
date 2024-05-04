These are the steps to start a new release branch once a group of stories are ready to be developed.

1. Checkout `main` branch
1. Fetch origin
1. Determine what's the next version number according to [Semantic Versioning 2.0.0](https://semver.org/)
1. Create a new branch with `release-` + the version number, for example: `release-1.1.0`
1. Edit the version number in the following files
    * `Memory.toc` **(⚠️ for each versions)**
      * `Title`
      * `Version`
    * `Memory.lua`
      * `MemoryCore.ADDON_VERSION`
    * `README.md`
      * Create a new version line with `### yyyy.mm.dd - version x.y.z`, replacing `x.y.z` with the version number
1. Commit those changes
1. Open a new release PR with the title `Release x.y.z`
```
This is the release branch for Memory x.y.z.

## Before merge

- [ ] Changelog contains all the release notes
```