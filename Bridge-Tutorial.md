PA's main purpose is to adjust items to be built individually, so this article assumes that you are planning to do so for mod-added items.

Note that this guide assumes that the reader is a player who just learned how to edit the INIs. If you are a modmaker, then the information will be still relevant, but expect a lot of unnecessary hand holding. Also make sure to check the chapter at the end.

# The `DataName`

Open up the files of the mod you are adapting and find the datanames (internal name(s) that the game uses) of the item you want to make finite. The datanames can be most easily found inside Localization/XComGame.int. You can find them by looking for lines that have square brackets (what we call header lines), for example `[SMG_MG X2WeaponTemplate]`. In that case, `SMG_MG` is the dataname. The actual name the player sees will be somewhere below the header line - here, this is the dataname for the Magnetic-tier SMG from Pavonis Interactive's SMG Pack mod.

# Items, items everywhere

When talking about items in XCOM 2, there are several key terms to understanding how they are organized. First you have the actual items that you equip on your soldiers. Those can be either infinite, built individually or granted under some other special circumstances (e.g. chosen weapons after research). Then you also have the squad upgrades (which you buy in vanilla game to get the next tier of items). Internally those are called "schematics" and are also items, which you "build" in engineering, but instead of appearing in your inventory, they have special logic attached that grants different item(s) that are usually infinite into your inventory.

In general, the goal of Prototype Armoury is to make the actual items you equip buildable directly, while removing the schematics from the game. Plus some other associated changes.

P.S. When we say "item" without clarifying, we refer to the equippable one, not the schematic.

# One does not simply make items finite

There are several approaches to achieving the conversion. The one usable in a specific case depends entirely on how the item is originally configured.

**Auto-convert** is designed for the most common case of "buy item-specific schematic, get the items upgraded". It handles effectively everything - you just need to specify the item dataname and costs for one difficulty - and the system will preform all the required changes. The downside is that it expects a very specific configuration from the original mod and will not work (correctly) even with a slightest deviation. Perhaps the most important requirement is for the schematic to be named the same way as the actual item + `_Schematic` suffix. This means that, for example, items that are granted when you buy a base game schematic *are not* suitable for the auto-convert.

A slightly more **manual approach** would be specifying all of the changes that the auto-convert does explicitly, which also allows you to (slightly) modify the individual bits to account for anything out of the ordinary. This requires a bit more thinking and more config entries to do, but is still within the means of non-programmers to achieve.

Finally, **writing unrealscript** will allow you to account for anything and everything, but is obviously more complicated and outside the scope of this guide.

P.S. If the item is directly buildable one piece at time, either in engineering or the proving grounds, no changes are needed 🙂

In summary:
- `SMG_MG` is buildable one at a time through a proving ground project: NO BRIDGE NEEDED
- `SMG_MG` is granted in infinite quantity after purchasing `SMG_MG_Schematic`: AUTO-CONVERT
- `SMG_MG` is granted in infinite quantity after purchasing `AssaultRifle_MG_Schematic`: MANUAL APPROACH
- Almost any other arrangement: MANUAL APPROACH or UNREALSCRIPT

# The files

As mentioned before, the localization `XComGame.int` file will be your best friend in finding the datanames of the items you want to change. However, the actual changes will not go there - they will need to go into `XComStrategyTuning.ini` (and `XComWeaponTuning.ini`, if you are adapting a primary or secondary weapon item).

The best option is for you to make a dedicated bridge mod where you will be placing those config files. If you can't/don't know how to do that, then you can edit the files in PA or the mod you are adapting, but if the respective mod is ever updated, you risk your changes being overwritten (which would be bad, especially in the middle of a campaign). However, updates won't override files which the original mod doesn't have, so you can create a subfolder and put your files there. **Important**: while the name of the subfolder is irrelevant (although it's a good idea to limit to only English letters, numbers and underscores) the filename (`XComStrategyTuning.ini` and `XComWeaponTuning.ini`) must match exactly, otherwise the game will never even load your "instructions".

Regardless of which exact files you are editing, it's a good idea to always keep PA's `XComStrategyTuning.ini` and `XComWeaponTuning.ini` open as well configs of other bridge mods - referencing an existing working example will help you produce the correct configs of your own.

P.S. Since you will need to work with multiple files, Notepad++ is highly recommended.

# The auto-convert

Follow the comments in PA's `XComStrategyTuning.ini`. Input the item dataname and the desired costs for the difficulty you're playing on. With auto-convert, there is no way to specify different costs for each difficulty.

# Manual approach

## Removing the schematic

First, we need to remove the schematic. To do that, the following is required in `XComStrategyTuning.ini`

```ini
[PrototypeArmoury.PATemplateMods]
+arrKillItems=(ItemName="{SchematicName}")
```

Replace `{SchematicName}` with the dataname of the schematic. Usually it's the same as the dataname of the equippable item plus a `_Schematic` suffix (but you're likely using the manual approach instead of auto-convert because this is *not* the case).

## Making the item directly buildable

`XComStrategyTuning.ini`:

```ini
[PrototypeArmoury.PATemplateMods]
+arrMakeItemBuildable=(ItemName="{DataName}")
```

Replace `{DataName}` with the name of the equippable item.

## Costs and requirements

Now this next step will vary depending on the type of the item. If it's a primary or secondary weapon, you'll need to go to `XComWeaponTuning.ini`. If it's any other type of item like a grenade, medikit, or armour, you will use `XComStrategyTuning.ini` again. Now that we've made the item buildable in engineering, we need to give it requirements and costs. Create a header line at the bottom of the file like so: `[{DataName} {TemplateType}]` where {DataName} is replaced with the item's dataname as usual. The {TemplateType} part of the header depends on the type of the item. Look in your mod's `XComGame.int` to find the correct template type (usually X2ItemTemplate, X2ArmorTemplate, or X2WeaponTemplate). Underneath the header, create two lines for the requirements and costs. Using the magnetic SMG as an example, the final product would look something like this:

```ini
[SMG_MG X2WeaponTemplate]

Requirements=(RequiredTechs[0]="MagnetizedWeapons", RequiredEngineeringScore=10, bVisibleIfPersonnelGatesNotMet=true)

Costs=(ResourceCosts[0]=(ItemTemplateName="Supplies", Quantity=12), ResourceCosts[1]=(ItemTemplateName="AlienAlloy", Quantity=2), ResourceCosts[2]=(ItemTemplateName="EleriumDust", Quantity=1))
```

The exact values of the resources will depend on your personal preference. A rough guide is to take the original cost of the item and divide by 6. Hopefully the mod you're adapting will have its schematic costs and tech requirements somewhere in its config files so you can copy and paste into here, but that's far from guaranteed. You may need to dig around the script files to find the item's costs and requirements.

### Difficulty variants

To make an item cost vary based on difficulty, add an extra config block like in the previous step, but this time add `_Diff_{Index}` onto the end of the item's dataname, where {Index} is replaced by the difficulty index (0, 1, 2, or 3 for Rookie, Veteran, Commander, or Legend). The final result would look like this for our previous example:

```ini
[SMG_MG_Diff_3 X2WeaponTemplate]

Costs=(ResourceCosts[0]=(ItemTemplateName="Supplies", Quantity=24), ResourceCosts[1]=(ItemTemplateName="AlienAlloy", Quantity=4), ResourceCosts[2]=(ItemTemplateName="EleriumDust", Quantity=2))
```

Typically, the cost of an item is the same on the three lower difficulties, and doubled on Legend as seen in the above example. Note that this config block has no definition of the requirements, just the costs. Remember that this block is *in addition to* the normal config block we made in the previous section, it does not replace it. The normal config block's costs will be applied to every difficulty that is not explicitly overridden as we have done here.

## Black market

Since the items originally were infinite, there was no point to selling them on the Black Market. Now they are individual, so it's a good idea to set the price that the BM will pay for them in `XComStrategyTuning.ini`:

```ini
[PrototypeArmoury.PATemplateMods]
+arrTradingPostModifiers=(ItemName="{DataName}", NewValue={Price})
```

Replace `{DataName}` with the name of the equippable item. Replace `{Price}` with a whole number (positive integer), e.g. `10`. Typically, the black market price is half of the original supply cost of the item.

# Conclusion

That's basically it, you just need to repeat the process for every item you wish to adapt. Note that different items introduced by the same mod could be setup differently, so a different approach might be needed for each one.

If you want to make a full Strategy Overhaul bridge, you should also [configure the infiltration values for Covert Infiltration](https://github.com/WOTCStrategyOverhaul/CovertInfiltration/wiki/Compatibility-(Technical)#configuring-infiltration-values).

# A note for mod authors

PA's (and CI's) config structure was designed in a way that would support including it directly into the original mod (which introduces the items) and take effect only when PA is loaded - that way you don't need to branch your code into "vanilla version" and "PA version". Furthermore, we discourage against checking for presence of PA and implementing a manual code change of items to individual build since that would miss out on the global cost multipliers system which automatically adjust the costs for cases when CI is in use and for cases when it's not. For details see https://github.com/WOTCStrategyOverhaul/PrototypeArmoury/blob/0f608dc3740dd3469a671c32d8db799e380654c3/PrototypeArmoury/Config/Items/XComStrategyTuning.ini#L27-L53