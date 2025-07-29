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

# BBP_Playables.Core.PlayableCharacter
* Description - The playable character container (All must be set via BBP_Playables.Core.PlayableCharacterBuilder<BBP_Playables.Core.PlayableCharacterComponent>)
## Instance Variables
* ### name
* * Class - String
* * Overwrites - Object.name
* * Description - The localized name for the playable character
* ### description
* * Class - String
* * Description - The localized description of the playable character
* ### flags
* * Class - BBP_Playables.Core.PlayableFlags
* * Description - The flags set for the playable character
* ### unlocked
* * Class - Boolean
* * Description - If true, the playable character will be available in the hide and seek menu. (They'll also be available in Random's roulette)
* ### startingItems
* * Class - ItemObject[]
* * Description - The starting items that the playable character contains
* ### prefab
* * Class - PlayerManager
* * Description - The prefab that the playable character is using before being created by CoreGameManager
* ### componentType
* * Class - Type
* * Description - The class that the playable character uses for their own gimmicks. (Type must only be PlayableCharacterComponent or a subclass of it)
* ### OnInitAction
* * Class - Action<PlayerManager, bool>
* * Description - Gets called during the PlayerManager's initialization, useful for Arcade Mode changes.

# BBP_Playables.Core.PlayableFlags
* Description - Flags used for BBP_Playables.Core.PlayableCharacter
* * UnlockedFromStart
* * * Description - This playable character is unlocked upon installing them (Excluding CYLN_LOON)
* * ContainsStartingItem
* * * Description - This playable character contains a starting item
* * Abilitiless
* * * Description - This playable character does not contain one or more abilities