# BBP_Playables.Core.PlayableCharsPlugin
* Description - Base plugin for the mod
## Static Variables
* ### IsRandom
* * Class - Boolean
* * Description - Checks if the playable character Random is selected

## Instance Variables
* ### Character
* * Class - BBP_Playables.Core.PlayableCharacter
* * Description - Current playable character chosen by the player

## Static Functions
* ### UnlockCharacter
* * Parameters - BepInEx.PluginInfo, String
* * Description - Unlocks the playable character from that mod.
* ### SetUnlockedCharacter
* * Parameters - BepInEx.PluginInfo, String, Boolean
* * Description - Set the playable character's unlocked status without calling the save action.