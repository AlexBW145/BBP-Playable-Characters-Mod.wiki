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

# BBP_Playables.Core.ConstructionStuff
* Description - Extension actions for quickly grabbing BBP_Playables.Core.PlayableCharacterMetaData, BBP_Playables.Core.PlrPlayableCharacterVars, or creating Tinkerneer's Inventions
## Static Functions
* ### CreateTinkerneeringObject<BBP_Playables.Core.TinkerneerObject>
* * Parameters - GameObject, BepInEx.PluginInfo, String, String, ItemObject[]
* * Optional Parameters - Boolean, RoomCategory
* * Description - Converts and makes the prefab an Tinkerneering Object
* ### GetMeta
* * Parameters - BBP_Playables.Core.PlayableCharacter
* * Returns - BBP_Playables.Core.PlayableCharacterMetaData
* * Description - Quickly grabs the metadata for the playable character
* ### GetPlayable
* * Parameters - PlayerManager
* * Returns - BBP_Playables.Core.PlrPlayableCharacterVars
* * Description - Quickly grabs the player's variable component