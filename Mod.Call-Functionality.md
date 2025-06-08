Reforged offers a few Mod.Call implementations for crossmod purposes.

All calls are in the format `reforged.Call("Function", parameters0...parametersN);` - for most of these Call methods, there are two options for return types:

1. `Get`, `Has` or other conditional statements return the appropriate data. For example, "HasBackpack" returns true/false, and "GetSavannaArea" returns a Rectangle which describes the savanna's generation area.
2. Anything else generally returns true/false if succeeded; for example, `AddUndead` returns true most of the time, false if the NPC type is already added.

Both have exceptions built in - if you use a call wrong, it should throw. This is meant to make crossmod as clear and explicit as possible. Assume that for every call listed here, using the wrong amount of parameters, invalid types, out of range values (when possible) or outside of specific times (such as using a worldgen call outside of worldgen), it will throw. 

## Conversion Calls (Upcoming)

Reforged adds a bunch of tools for allowing cross mod conversion - for example, if I made a Wasteland evil alternate, I would be able to add a Wasted Savanna through mod calls.

Refer to the [Conversions page](https://github.com/GabeHasWon/SpiritReforged/wiki/Conversions-(Upcoming)) for more info.

## "AddUndead"

Registers the given NPC ID as an "undead" creature for use in the Safekeeper's Ring functionality. 

There are two overloads:

```cs
bool Call("AddUndead", int npcType)
```

Simply adds the ID as an undead type. The death animation is enabled by default. Returns false if the NPC was already added to the types set.

```cs
bool Call("AddUndead", int npcType, bool excludeDeathAnim)
```

Same as the above, but optionally stops the death animation functionality from working. This is in case your NPC already has a death animation that you don't want overriden.

## "GetSavannaArea"

One overload, returns a Rectangle that describes the savanna's generation area. Returns an invalid or useless rectangle outside of worldgen, or before the Savanna pass.

```cs
Rectangle Call("GetSavannaArea")
```

## "SetSavannaArea"

Sets the savanna's generation area during worldgen. This should be used if you have custom generation for the Savanna, or you need to modify the area for some reason. It then returns the Rectangle if successful.

```cs
Rectangle Call("SetSavannaArea", Rectangle area)
```

## "AddPotionVat"

Adds a potion to be used in Reforged's potion vats.

```cs
bool Call("AddPotionVat", int/short/ushort itemId, Color color, bool decorative)
```

Adds the potion itemID as a potion that can be in a potion vat, the associated color for said potion, and if the potion is decorative.

Decorative potions do not spawn naturally, instead only being able to be placed manually by players. Otherwise, Reforged will naturally spawn with any non-decorative potion vat at random.

This method only returns true; invalid calls will throw.

## "HasBackpack"

Returns if the player is wearing a backpack. Useful if you want to check if the backpack slot is in use, or if you need to adjust UI in accordance to the new slots next to the ammo inventory.

```cs
bool Call("HasBackpack", Player player)
```

## "AddPotstiaryRecord"

Registers a custom Potstiary entry using the provided info. Entry saving and unlock logic is automatically handled by Reforged once registered, but placeable item and recipe logic is not.

Only the first four arguments are necessary to register an entry, as shown:

```cs
bool Call("AddPotstiaryRecord", int/ushort tileType, int[] styles, string key);
```

Any number of additional arguments can be added in the following order for a more detailed entry:

```cs
bool Call("AddPotstiaryRecord", int/ushort tileType, int[] styles, string key, byte rating, bool/Func<bool> hidden, bool/Action<int, ILoot> lootTable, LocalizedText description, LocalizedText displayName);
```

Passing `true` into the "lootTable" argument uses the vanilla pot loot table, and `false`, the default, uses no loot table. Otherwise, you can pass a method for a completely custom table.

## "PotDiscovered"

Returns whether a pot of the given Potstiary key was discovered by the player.

```cs
bool Call("PotDiscovered", string key, Player player);
```