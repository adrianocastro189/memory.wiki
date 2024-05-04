The following steps are executed when a release branch is deployed to a new addon version.

1. Checkout the [release branch](https://github.com/adrianostanley/memory/wiki/Opening-a-release-branch)
1. Fetch and pull
1. Open the `README.md` file
    * Update `yyyy.mm.dd` with the release date
    * Update the documentation if necessary
1. Make sure all `.toc` files have their `## Interface:` number updated
1. Push the changes
1. Open the game and check if no LUA errors are thrown
1. Merge the [release PR](https://github.com/adrianostanley/memory/wiki/Opening-a-release-branch) into `main`
1. Checkout the `main` branch
1. Do a `/reload` in the game to double check if no errors are thrown
1. Create a [release](https://github.com/adrianostanley/memory/releases) following the past releases standards
1. Download the _Source code (zip)_ to any folder (or even to your Desktop)
1. Extract its contents
    * You may have a folder called `memory-x.y.z` where `x.y.z` is the current version
1. Remove the `.github` folder
1. Rename this folder to `Memory` and zip it again to `memory-x.y.z.zip`
    * You may have the following structure: `memory-x.y.z.zip` > 📁 Memory > addon files
1. Open the [CurseForge addon page](https://www.curseforge.com/wow/addons/memory/files) and click on the [**⬆️ File**] button
    * Select the `.zip` file
    * Leave the **Display Name** field empty
    * Select `Release` as the **Release Type**
    * Select `Markdown` below the **Changelog** field
    * Paste the changelog entries
    * Select the supported WoW versions
1. Click on the [**⚙️ Manage Project**] button and the on the **Description** tab
    * Paste the full `README.md` content into the description field
    * Save it
1. Upload any new screenshots if there are new highlight features