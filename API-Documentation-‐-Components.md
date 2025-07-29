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