The Generation Configuration API is an API built to easily allow modifying values inserted into world generation, which then allow for a TON of freedom on the player's end. 

<img width="930" height="592" alt="image" src="https://github.com/user-attachments/assets/8cb83f7a-1760-4160-93bb-e1dfe02ccc88" />

For a user, it's easy to use, and allows saving/loading custom presets (or loading folders of presets as desired).

For a developer, the API is relatively simple, and is split into two portions: strong reference (required dependency) and weak reference (optional dependency). If you first need to set up either of these dependencies, check [tMod page on cross-mod referencing.](https://github.com/tModLoader/tModLoader/wiki/Expert-Cross-Mod-Content) Notably, you will have to obtain the mod's dll, which can be obtained by cloning this repository, building the mod, and checking the /bin/net8.0/ folder. You should also take the xml as that'll add documentation to Reforged's code.

For the purposes of this discussion, I will be using the code I wrote for Verdant to test the systems, alongside Reforged's own configurations. You can find that code [here for Verdant,](https://github.com/GabeHasWon/VerdantMod/blob/1.4.4/World/GenConfiguration.cs) and spread throughout Reforged's generation. There may be some mod-specific functionality shown here, but it should be applicable fairly simply regardless.

***

# Strong References

Strong references have it easy. The API built-in to Reforged is built to work with any mod; setup is as follows.

### 1. Add your mod to the LoadingMods list: `GenConfigLoader.LoadingMods.Add(YourModHere);` in a Load function

This allows your mod to load its generation configs.

### 2. Make any class you want inherit `IGenerationPage`, such as this:

```cs
public class VerdantGenerationPage : IGenerationPage
{
    // Page name, page back (the main element for the UI - doesn't need the outline) and page button (for use in the next/back buttons in the UI, also doesn't need outline)
    PageInfo IGenerationPage.Info => new("Verdant", ModContent.Request<Texture2D>("Verdant/World/ConfigPageBack"), ModContent.Request<Texture2D>("Verdant/World/ConfigPageButton"));

    // This should just point to your own mod.
    Mod IGenerationPage.Mod => VerdantMod.Instance;
}
```

This marks a class as something that contains configurable members (specifically, writeable fields or settable properties), alongside the name of the page (internal only), and the background element and button used for it. You can find the templates/outlines used for the textures [here](https://github.com/GabeHasWon/SpiritReforged/tree/master/Common/WorldGeneration/GenConfiguration). 

Pages can be split across classes, alongside containing default presets, which will be explained later.

### 3. Add fields or properties that you'll use for configuration, such as these:

```cs
	[GenConfigurable(0f, 1f, 0.01f)]
	[Slider]
	private static float BannerChance = 1 / 20f;

	[GenConfigurable(1, 50)]
	[ReverseMinMax]
	[Slider]
	[Denominator]
	private static int CenserChance = 3;
```

There are two stipulations for "configurable" members. They must be

**a.** Writeable (so non-readonly, and settable for properties)

**b.** Decorated with [GenConfigurable], which also defines the minimum, maximum and step

You'll also see the additional attributes, alongside one not shown called `PriorityModifierAttribute`. They do as follows:

**ReverseMinMax:** Reverses the minimum or maximum of this configuration, so clicking the "All Max" button sets it to the minimum, and same for maximum. This is useful for values where the minimum creates the maximum generation - such as values which check a 1/x chance, like CenserChance shown.

**Slider:** If the configuration is a slider or not

**Denominator:** If the configuration is a denominator, which changes the display from `Value: x` to `Value: 1/x`

**PriorityModifier:** The name of a config is provided to this attribute, i.e. `PriorityModifierAttribute[("OtherConfig")]`, which would define which config this configuration comes *after*. Useful for ordering

Furthermore, the following data types are supported: `int, uint, ushort, sbyte, byte, float, double, long, ulong, GenRange, GenRangeF, enum`

(Note: Only integral enum types are supported)

Once that is done, build the mod. This will automatically create localization, under `Mods.YourMod.GenConfigs.Pages`, for every configurable member. From there, you're done! You just need to use your configured value in your world generation code, and it'll work as expected.

### Presets & Page Clones

Finally, presets and page clones. Presets allow you to create curated "samples" of your customized generation. They can be defined in the IGenerationPage Info's initializer: 

```cs
PageInfo IGenerationPage.Info => new("Surface", DrawHelpers.RequestLocal(GetType(), "SurfacePage", false), DrawHelpers.RequestLocal(GetType(), "SurfacePageButton", false))
{
	Presets =
	[
		new("Whimsical", 
			[
				new IndividualPreset(nameof(CustomCaves.ReforgedCaveWeight), 10f),
				new IndividualPreset(nameof(StargrassMicropass.MaxStargrassCount), 400),
				new IndividualPreset(nameof(KarstEntrance.SizeMultiplier), 4f),
				new IndividualPreset(nameof(ScarecrowDiscovery.FieldSize), 40),
				new IndividualPreset(nameof(ButterflyMicropass.ButterflyCountMax), 8),
			]),

		new("Treacherous", 
			[
				new IndividualPreset(nameof(CustomCaves.ReforgedCaveWeight), 10f),
				new IndividualPreset(nameof(HalfWidth), 200),
				new IndividualPreset(nameof(MaxDepth), 600),
				new IndividualPreset(nameof(KarstEntrance.SizeMultiplier), 0.2f),
				new IndividualPreset(nameof(StargrassMicropass.MaxStargrassCount), 2),
				new IndividualPreset(nameof(ScarecrowDiscovery.FieldSize), 4),
			]),
	]
};
```

This would define two presets, Whimsical and Treacherous, using the given preset values. Each `IndividualPreset` should match the name of a configurable member, and its value. Values not included will not be changed.

You may want to reuse pages throughout many files/classes. This is easy to do as well:

```cs
	PageInfo IGenerationPage.Info => new()
	{
		CopiedPage = new CanyonEntrance(),
	};
```

This code would copy the PageInfo that CanyonEntrance defines, reducing the amount of code needed, while also defining the current class as a generation page. The CopiedPage must itself define the final Info; so you could not have A copy B, which itself copies C - A and B would both have to copy C.

# Weak Reference

While the fundamental idea is the same, Weak References have to write code much more defensively, and thus cannot directly use the API. This means there's an API that Reforged exposes that allows other mods to arbitrarily add their own configurable elements, and I'll also include the sample code I used for Verdant's implementation. 

Weak reference development is split into three parts:

### 1. Creating a safe IGenerationPage class

```cs
[ExtendsFromMod("SpiritReforged")]
[JITWhenModsEnabled("SpiritReforged")]
public class BackslatePage : IGenerationPage
{
    PageInfo IGenerationPage.Info => new("Backslate", ModContent.Request<Texture2D>("Verdant/World/BackslatePageBack"), ModContent.Request<Texture2D>("Verdant/World/BackslatePageButton"));
    Mod IGenerationPage.Mod => VerdantMod.Instance;
}
```

This defines a page that will not be loaded if SpiritReforged is enabled. It is otherwise the same as a strong reference IGenerationPage, but since it will not be enabled if Reforged is on, it cannot be attached to an existing class.

### 2. Create a normal class containing configurables

```cs
public class BackslateConfiguration
{
    [BindToGenConfig(0.2f, 3, 1, true)]
    public static float BackslateMicrobiomeModifier { get; set; } = 1;

    [BindToGenConfig(1f, 2.5f, 1f, true)]
    public static float BackslateSizeModifier { get; set; } = 1f;

    [BindToGenConfig(1, 6, 1, true)]
    public static float BackslateSpam { get; set; } = 1;
}
```

Size reduced for ease of reading. This is using the custom BindToGenConfig system, which is a simple information attribute that mimics the in-house or strong reference attributes:

```cs
[AttributeUsage(AttributeTargets.Field | AttributeTargets.Property)]
public class BindToGenConfigAttribute(object min, object max, object step, bool slider = false, bool reverseMinMax = false,
    bool denominator = false, string? priorityConfig = null) : Attribute
{
    public readonly object Minimum = min;
    public readonly object Maximum = max;
    public readonly object Step = step;
    public readonly bool Slider = slider;
    public readonly bool ReverseMinMax = reverseMinMax;
    public readonly bool Denominator = denominator;
    public readonly string? PriorityConfig = priorityConfig;
}
```

### 3. Load the configuration

```cs
public class VerdantGenConfigLoader : ILoadable
{
    void ILoadable.Load(Mod mod)
    {
        if (!ModLoader.HasMod("SpiritReforged"))
            return;

        LoadBindings();
    }

    [JITWhenModsEnabled("SpiritReforged")]
    private static void LoadBindings() => VerdantGenerationLoading.LoadBindings();

    void ILoadable.Unload()
    {
    }
}
```

This class solely is meant to load, check if Reforged is enabled, then *actually* load the bound configurations. The actual loading is:

```cs
public class VerdantGenerationLoading
{
    internal static void LoadBindings()
    {
        GenConfigLoader.LoadingMods.Add(VerdantMod.Instance);

        GenConfigLoader.CrossmodConfigurables.Add("Verdant/Verdant", LoadConfigsFrom<VerdantGenConfiguration>);
        GenConfigLoader.CrossmodConfigurables.Add("Verdant/Backslate", LoadConfigsFrom<BackslateConfiguration>);
    }

    private static List<(MemberInfo, ConfigInfo)> LoadConfigsFrom<T>()
    {
        Type type = typeof(T);
        List<(MemberInfo, ConfigInfo)> configs = [];

        foreach (FieldInfo field in type.GetFields())
        {
            if (field.GetCustomAttribute<BindToGenConfigAttribute>() is BindToGenConfigAttribute gen)
            {
                GenConfigParameters parameters = new(gen.Minimum, gen.Maximum, gen.Step);
                configs.Add((field, new ConfigInfo(parameters, gen.ReverseMinMax, gen.Slider, gen.Denominator, gen.PriorityConfig)));
            }
        }

        foreach (PropertyInfo field in type.GetProperties())
        {
            if (field.GetCustomAttribute<BindToGenConfigAttribute>() is BindToGenConfigAttribute gen)
            {
                GenConfigParameters parameters = new(gen.Minimum, gen.Maximum, gen.Step);
                configs.Add((field, new ConfigInfo(parameters, gen.ReverseMinMax, gen.Slider, gen.Denominator, gen.PriorityConfig)));
            }
        }

        return configs;
    }
}
```

This adds the mod to `GenConfigLoader.LoadingMods`, then manually adds all of the configurable elements in the mod's two configuration container types through `LoadConfigsFrom<T>`. From thereon, it works the same as a strong reference as long as you're careful to keep Reforged references purely optional. Be wary!

If you choose to go for a different system, the only thing you need is to add a delegate to `GenConfigLoader.CrossmodConfigurables.Add` by page full name ("YourMod/PageName") that returns a member alongside the configuration information. The code above simply replicates Reforged's in-house API.

### Notes

While the weak reference API does fundamentally everything someone would want to do, it does not have some functionality. Aside from being unable to reference attributes directly, it also cannot use the utility classes GenRange/GenRangeF, which are useful for simplifying configurables for something like a chest's items' minimum and range.

Error reporting may also be sub-par or hard to use, as it has not been thoroughly tested. If you experience issues and don't know how to fix them, contact me (GabeHasWon) on the Discord: https://discord.com/invite/013k6H2ufdQjco5kv

***

That should be everything required to make the system work. If you create something with this, please join the Discord and show us! We love seeing others create things with us.
