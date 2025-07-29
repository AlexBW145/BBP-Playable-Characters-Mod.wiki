# BBP_Playables.Core.PlayableCharacterComponent
* Description - Component used for a playable character's gimmick
## Instance Variables
* ### pm
* * Class - PlayerManager
* * Description - The player manager upon initialization, cannot be grabbed by other components

## Instance Functions
* ### Start
* Description - Gets called by UnityEngine after initialization
* ### Initialize
* * Description - Gets called within the PlayerManager's initialization, useful for modifying stuff before the game managers initialize.
* ### GameBegin
* * Parameters - BaseGameManager
* * Description - Gets called after the game has begun
* ### SpoopBegin
* * Parameters - BaseGameManager
* * Description - Gets called after spoop mode has begun

# BBP_Playables.Core.PlrPlayableCharacterVars
* Description - Variables used for multiple players
## Static Variables
* ### PlayerPlayables
* * Class - BBP_Playables.Core.PlrPlayableCharacterVars[]
* * Description - All players with that component including the local player

## Static Functions
* ### GetPlayable
* * Parameters - Int
* * Returns - BBP_Playables.Core.PlrPlayableCharacterVars
* * Description - Grabs the variables from the chosen player
* ### GetLocalPlayable
* * Returns - BBP_Playables.Core.PlrPlayableCharacterVars
* * Description - Grabs the variables from the local player

## Instance Functions
* ### GetCurrentPlayable
* * Returns - BBP_Playables.Core.PlayableCharacter
* * Description - Grabs the current playable character from that player
* ### GetPlayer
* * Returns - PlayerManager
* * Description - Grabs the current manager from that player

# BBP_Playables.Core.TinkerneerObject
* Description - The base component for Tinkerneer's inventions
## Instance Variables
* ### requiredItems
* * Class - ItemObject[]
* * Description - The requires items for creating that invention
* ### desc
* * Class - String
* * Description - Unused
* ### tinkerneerCharExclusive
* * Class - Bool
* * Description - Whenever the Tinkerneer playable character can only create this or anyone with the Tinkerneering Wrench can create this.
* ### rm
* * Class - RoomCategory
* * Description - Forces the invention to be only creatable into that room, leave it as RoomCategory.Null to be creatable anywhere

## Instance Functions
* ### Create
* * Parameters - ItemManager
* * Description - Invoked after the invention has been created, use it for its initialization.
* ### AppropriateLocation
* * Parameters - Cell
* * Description - If true, the invention will be added into the creation page. Overwrite it to make sure that it gets initialized correctly.