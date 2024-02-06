# Introduction

If you open an issue with a bug report or a feature request, there's a decent chance that I'll ask if you are interested in playtesting the beta release before I officially release it to the community! You never have to, but it's always nice to get additional testers looking at it. This wiki page will serve as a guide for how to download the beta release and install it.

# Installing Beta Releases
## Downloading The Beta Release

Before you install anything, you have to download it first! I will provide a link to the beta release on GitHub in the issue that you opened up.

1. Download the beta release DLL file from the link I gave to you.
    - It will only ever be _one_ .dll file per mod. I will never do one beta release with two mods in it. One mod may have multiple beta releases though, but each one is its own link.
![image](https://github.com/Doug-Murphy/LethalCompanyMods/assets/1383347/f9008ab0-4066-4c1c-9610-6a5236a334c4)

2. Save the file to wherever you'd like. Follow the instructions below for where to move the .dll file to.

## r2modman
1. Open r2modman

2. Select the profile that you would like to use for playtesting.
    - This can be the same profile as you normally use, or a completely new one. The choice is yours.
![image](https://github.com/Doug-Murphy/LethalCompanyMods/assets/1383347/7c5e7260-0dd2-49cb-830a-21756b5e8423)

3. (Recommended) Disable the mod that you are playtesting.
    - There's a good chance that I've already incremented the version so that it is greater than the version you have installed. In which case, BepInEx will load the beta version and ignore your installed version. However, I might forget to do this. :) So you should just disable it for safety.
![image](https://github.com/Doug-Murphy/LethalCompanyMods/assets/1383347/e87f7b6a-e8cd-43d5-ab7e-c7a302a08d6c)

4. Click "Settings" on the left navigation and then "Browse profile folder" under the "All" tab.
    - If nothing pops up, there's a good chance that it opened up _behind_ r2modman. Just minimize r2modman.
![image](https://github.com/Doug-Murphy/LethalCompanyMods/assets/1383347/e5434619-dece-4847-aa32-3c7e5dc9766e)

5. In the explorer window that opened up, navigate into `BepInEx\plugins`

6. Place the .dll file for the beta release into this folder.
    - It can be in this folder, or any folder within this folder. But put it here just for avoiding confusion and convenience of deleting it later.
![image](https://github.com/Doug-Murphy/LethalCompanyMods/assets/1383347/be89911c-b9e2-4005-ab88-5d5a3570027b)

7. (Recommended) Back up your config file for this mod.
    1. Navigate to the `BepInEx\config` folder.
    2. Rename the existing .cfg file to something else. Anything else works, but I suggest just adding .bak to the end.
        - Ex: Rename `GuysNight.LethalCompanyMod.BalancedItems.cfg` to `GuysNight.LethalCompanyMod.BalancedItems.cfg.bak`
![image](https://github.com/Doug-Murphy/LethalCompanyMods/assets/1383347/6f327819-ab5e-4d6d-83dd-2d316173c7a6)

## Thunderstore Mod manager
It's _very_ similar to r2modman. I do not use Thunderstore Mod Manager, so I do not have specific instructions for that tool.

# Uninstalling Beta Releases
When you are finished playtesting that beta version, you will want to uninstall it. You might be installing a newer beta version, or I have officially released it. _Official releases should always be used instead of the beta releases._

1. Navigate to the `BepInEx\plugins` folder from the installation instructions above.
2. Delete the .dll file that you placed in here for the mod that you are playtesting.
3. (Recommended) Restore your existing .cfg file that you backed up earlier by deleting the .cfg file, and removing .bak from the backup file.