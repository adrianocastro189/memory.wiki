These are the steps to start a new release branch once a group of stories are ready to be developed.

1. Checkout `main` branch
1. Fetch origin
1. Determine what's the next version number according to [Semantic Versioning 2.0.0](https://semver.org/)
1. Create a new branch with `release-` + the version number, for example: `release-1.1.0`
1. Edit the version number in the following files
    * `Memory.toc`
      * `Title`
      * `Version`
    * `Memory.lua`
      * `MemoryCore.ADDON_VERSION`
    * `README.md`
      * Create a new version line with `### yyyy.mm.dd - version x.x.x`, replacing `x.x.x` with the version number
1. Commit those changes
1. Open a new release PR (_TODO: Add the release PR details_)