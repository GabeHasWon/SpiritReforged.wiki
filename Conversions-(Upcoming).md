Reforged adds a bunch of tools for allowing cross mod conversion - for example, if I made a Wasteland evil alternate, I would be able to add a Wasted Savanna through mod calls. This works by registering tile-to-tile conversions by a conversion id, which then Reforged will automatically use.

This is an extension of the [Mod Calls](https://github.com/GabeHasWon/SpiritReforged/wiki/Mod.Call-Functionality) page, and behaves the same, just for specifically conversions.

Furthermore, you can see an example of these in use using the [Spirit Crossmod example mod.](https://github.com/GabeHasWon/ExampleSpiritCrossmod)

## "RegisterConversionSet"

Registers a conversion set keyed by the first and second arguments, resulting in the final provided tile type.

```cs
bool Call("RegisterConversionSet", string setName, int conversionType/tileType, int resultingTileType)
```

A conversion set is an internal utility used by Spirit to simplify conversion behaviour spanning multiple different tiles, so that modders can avoid registering conversions explicitly for every tile type. For example, Savanna grass and all of its variants share a set, which can be accessed using the internal name `SavannaGrass`. By convention, the name of a set equals the internal name of the default, or purity tile related to it.

In order to become familiar with conversion sets and how they're used, you may need to look up specific examples in the source code. The second argument of a set relies on the nature of the tile and is therefore not consistent. Tiles in Spirit convert through one of two methods; the `ModTile.Convert` hook, usually used by solid single tiles; and the `ModTile.TileFrame` hook, used by anchored frame-important tiles. If a tile converts using the first method, the second argument of the set will be a conversion ID. If a tile uses the second method, the second argument will be a tile ID (the anchor).

If you need to register multiple conversions to a single set at once, you can pass the final two arguments as a dictionary, like so:

```cs
bool Call("RegisterConversionSet", string setName, Dictionary<int, int> conversionTypes/tileTypes)
```

## "AddSavannaTree"

In order to stop people from needing to clone a lot of code, or add a weak reference, we allow arbitrary copies of Acacia trees through this call. It behaves exactly like a normal Savanna tree, just with different sprites.

```cs
(bool, int) Call("AddSavannaTree", string texturePath, string name, Func<int[]> anchorTypes)
```

Using the textures at `texturePath` - which are in [this format](https://github.com/GabeHasWon/SpiritReforged/blob/master/Content/Savanna/Tiles/AcaciaTree/AcaciaTree.png) - with the internal name `name`, create an Acacia tree clone that anchors only on any of `anchorType` (which would usually be your converted SavannaGrass).

This method returns if it succeeded in adding the tree through `mod.AddContent` and either the resulting tile type if desired or -1 if it failed as a `(bool, int)`.