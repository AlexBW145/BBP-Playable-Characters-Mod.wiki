# The Basics
Once you've successfully setup your project, you can start creating your own playable character. But first, you need to insert the following before proceeding:

* A pre-loading event for MTM101API
* A save handler for the game itself, maintained by MTM101API
* Your assets, duh.
* The info from your plugin

If you are clueless, here's an example:
```c#
internal static BepInEx.PluginInfo info { get; private set; }
private void Awake()
{
    Harmony harmony = new Harmony(PluginInfo.PLUGIN_GUID);
    info = Info;
    harmony.PatchAllConditionals();
    LoadingEvents.RegisterOnAssetsLoaded(Info, PreLoad(), false);
    ModdedSaveGame.AddSaveHandler(Info);
}
```

Now you can actually create your playable character in your pre-load `void` or `IEnumerator`, it's quite the process, but not that organized due to this API not having a builder for the playable character creation. Currently it would look like this:
```c#
IEnumerator PreLoad()
{
    yield return 1;            
    yield return "Insert some process here...";
    PlayableCharsPlugin.characters.AddRange([new PlayableCharacter(Info, "The New One",
    "Desc_NewOne",
    PlayableCharsPlugin.assetMan.Get<Sprite>("Portrait/Placeholder"), PlayableFlags.None)
    {
        slots = 3,
        walkSpeed = 19f,
        runSpeed = 26f,
        staminaMax = 110f,
    }]);
}
```

If you managed to view your playable character in the character select screen, then congratulations!
# The Not Basics
If you want your playable character to have their own custom item or mechanic, it's possible, but this section is WIP right now.