# Creating the project
You are likely requiring Visual Studio 2022 for this, as that's my only coding app for BepInEx projects.
## From Templates
There are at least these ones I could find...
* [BepInEx.Templates](https://github.com/BepInEx/BepInEx.Templates) (Used for installing the BepInEx 5 project template)
* [Baldi's Basics Plus BepInEx Mod Project](https://gamebanana.com/tools/17472) (Could be the same result as installing BepInEx.Templates, but process of installation is different. Also gives you a head start with the MTM101API)
## From Blanks
Unfortunately, I can't seem to put them here, but you can search one up with your search engine.
# Assemblies
After booting up your new project, you can go to your **solution explorer** tab and find your designated project file until **Dependencies** is shown on the project's root from the .sln root.
After locating Dependencies, right click on it and click **Add Project Reference**. Head to **Browse** on the Reference Manager and click the **Browse...** button and then locate the following .dlls:
* `MTM101BaldAPI.dll` (If missing)
* `Assembly-CSharp.dll` (Located in `\Baldi's Basics Plus\BALDI_Data\Managed`)
* `BBPPlayables_Core.dll` (Required)

If your addon loads in before the core mod itself, place `[BepInDependency("alexbw145.baldiplus.playablecharacters", BepInDependency.DependencyFlags.HardDependency)]` to below where you defined the `BepInPlugin`.

You are all done [unless you still need to set up the project for MTM101API](https://gamebanana.com/tuts/17789)