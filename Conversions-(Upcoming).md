Reforged adds a bunch of tools for allowing cross mod conversion - for example, if I made a Wasteland evil alternate, I would be able to add a Wasted Savanna through mod calls. This works by registering tile-to-tile conversions by a conversion id, which then Reforged will automatically use.

This is an extension of the [Mod Calls](https://github.com/GabeHasWon/SpiritReforged/wiki/Mod.Call-Functionality) page, and behaves the same, just for specifically conversions.

Furthermore, you can see an example of these in use using the [Spirit Crossmod example mod.](https://github.com/GabeHasWon/ExampleSpiritCrossmod)

## "RegisterConversionTable"

Takes a conversion ID and registers a conversion set for it using the given dictionary. This will only return true, throwing otherwise.

```cs
bool Call("RegisterConversionTable", int conversionType, Dictionary<int, int> tileToTileConversion)
```

The dictionary is always indexed by `reforgedId`, so if you want to convert `SavannaGrass` to `yourTileId`, you'd `Add(reforged.Find<ModTile>("SavannaGrass").Type, yourTileId);` You may want to get our content, such as SavannaGrass, with TryFind for safety.

If the conversion already has a handler registered, it will add the dictionary to the existing handler.

## "RegisterConversionTile"

Like RegisterConversionTable, but for only one tile. This will only return true, throwing otherwise.

```cs
bool Call("RegisterConversionTile", int conversionType, int reforgedTile, int convertedTile)
```

Allows the given reforgedTile to convert into convertedTile when converted by conversionType. Creates a handler if there isn't one already.

## "AddSavannaTree"

In order to stop people from needing to clone a lot of code, or add a weak reference, we allow arbitrary copies of Acacia trees through this call. It behaves exactly like a normal Savanna tree, just with different sprites.

```cs
(bool, int) Call("AddSavannaTree", string texturePath, string name, Func<int[]> anchorTypes)
```

Using the textures at `texturePath` - which are in [this format](https://github.com/GabeHasWon/SpiritReforged/blob/master/Content/Savanna/Tiles/AcaciaTree/AcaciaTree.png) - with the internal name `name`, create an Acacia tree clone that anchors only on any of `anchorType` (which would usually be your converted SavannaGrass).

This method returns if it succeeded in adding the tree through `mod.AddContent` and either the resulting tile type if desired or -1 if it failed as a `(bool, int)`.