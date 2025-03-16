Asset Icon Library supports various ways to create your own icon pack, utilizing AIL's APIs. There's 3 ways that you can use, we'll go over them in this guide.

> In all cases, AIL supports any image types, including most popularly PNGs, SVGs, and JPEGs.
>
> When referencing an asset, whether explicitly or with a file's name, it's best to use the `PrefabType.PrefabName` format for accuracy, although using only the `PrefabName` will work as well.

**Examples of valid names:**
* BuildingPrefab.EU_CommercialHigh01_L4_2x4.png
* NA_ResidentialLow01_L2_2x2.png
* ZonePrefab.NA_ResidentialLow.svg


# Including Asset Icons
This is the easiest and most straightforward method. Requiring no code.

Simply include image files in a folder called `AIL` (or `.AIL`) will let Asset Icon Library know that the image files inside that folder can be used and be matched to assets in the game.

You can reference icons from these folders using the following URL: `coui://ail/YourImageFile.png`

SubFolders are supported, resulting in a URL like: `coui://ail/nestedFolder/YourSvgFile.svg`




# Using an Asset Map
This is a slightly more advanced option, still requiring no code.

You'll need to include one or multiple files with the `.ail` extension in your mod's folder.

This file should contain a JSON dictionary, mapping prefabs to image files inside your mod, or other prefabs.

For example:
```
{
   "PrefabType.Asset1": "PrefabType.VanillaAsset0",
   "PrefabType.Asset2": "Icons\\ABC.png"
}
```
This will let Asset Icon Library know that the "Asset1" prefab should use the same icon that "VanillaAsset0" does.

And also make "Asset2" use the `ABC.png` file present in the `Icons` subfolder of your mod.


Using this method, you can reference icons in your mod using the following URL: `coui://ail/YourImageFile.png` where `YourImageFile.png` is in the main folder of your mod.

SubFolders are supported, resulting in a URL like: `coui://ail/nestedFolder/YourSvgFile.svg`




# Using the code API (Custom Folders)
This method allows for more dynamic icon maps, while keeping it simple.


This uses a similar approach to the first folder method, except that it allows you to set a custom folder instead of just the one in your mod folder.

To do that, you'll need to include a specific method in your `IMod` class like so:
```
public static IEnumerable<string> GetIconsRootFolders(string style) // parameter is optional
{
    yield return Path.Combine(EnvPath.kUserDataPath, "ModsData", "ModName", "Resources");
}
```

You can also remove the `string style` parameter if you do not need it. Otherwise, the value of that `style` parameter represents the selected icon style selected by the user in Asset Icon Library's options. These include:
* White
* Colored
* ColoredPropless


Just like the folder method, Asset Icon Library will take care of mapping your image files to assets based on file names.




# Using the code API (Asset Map)
This last method allows for even more customization, using a code mod to dynamically map out asset icons.


This uses a similar approach to the previous Asset Map method, except that the dictionary is provided using code.

To do that, you'll need to include a specific method in your `IMod` class like so:
```
public static Dictionary<string, string> GetIconsMap(string style) // parameter is optional
{
    if (Settings.FlagType == Style1)
    {
        return new Dictionary<string, string>()
        {
            { "PrefabType.PrefabName", "Style1/PrefabIcon.svg" }
        };
    }

    if (Settings.FlagType == Style2)
    {
        return new Dictionary<string, string>()
        {
            { "PrefabType.PrefabName", "Style2/PrefabIcon.svg" }
        };
    }

    return new Dictionary<string, string>();
}
```

You can also remove the `string style` parameter if you do not need it. Otherwise, the value of that `style` parameter represents the selected icon style selected by the user in Asset Icon Library's options. These include:
* White
* Colored
* ColoredPropless


Just like the Asset Map method, you can both reference another asset, or an image file in your mod. And reference them using the same URLs.