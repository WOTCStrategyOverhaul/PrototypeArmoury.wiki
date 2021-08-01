PA's main purpose is to adjust items to be built individually, so this article assumes that you are planning to do so for mod-added items.

Note that this guide assumes that the reader is a player who just learned how to edit the INIs. If you are a modmaker, then the information will be still relevant, but expect a lot of unnecessary hand holding. Also make sure to check the chapter at the end.

# The `DataName`

Open up the files of the mod you are adapting and find the datanames (internal name(s) that the game uses) of the item you want to make finite. The datanames can be most easily found inside Localization/XComGame.int. You can find them by looking for lines that have square brackets (what we call header lines), for example `[AssaultRifle_CG X2WeaponTemplate]`. In that case, `AssaultRifle_CG` is the dataname. The actual name the player sees will be somewhere below the header line - here, this is the dataname for the Coil Rifle from Long War 2.

# Items, items everywhere

When talking about items in XCOM 2, there are several key terms to understanding how they are organized. First you have the actual items that you equip on your soldiers. Those can be either infinite, built individually or granted under some other special circumstances (e.g. chosen weapons after research). Then you also have the squad upgrades (which you buy in vanilla game to get the next tier of items). Internally those are called "schematics" and are also items, which you "build" in engineering, but instead of appearing in your inventory, they have special logic attached that changes (upgrades) other items.

In general, the goal of Prototype Armoury is to make the actual items you equip buildable directly, while removing the schematics from the game. Plus some other associated changes.

P.S. When we say "item" without clarifying, we refer to the equippable one.

# One does not simply make items finite

There are several approaches to achieving the conversion. The one usable in a specific case depends entirely on how the item is originally configured.

**Auto-convert** is designed for the most common case of "buy item-specific schematic, get the items upgraded". It handles effectively everything - you just need to specify the item dataname and costs for one difficulty - and the system will preform all the required changes. The downside is that it expects a very specific configuration from the original mod and will not work (correctly) even with a slightest deviation. Perhaps the most important requirement is for the schematic to be named the same way as the actual item + `_Schematic` suffix. This means that, for example, items that upgrade when you buy a base game schematic *are not* suitable for the auto-convert.

A slightly more **manual approach** would be specifying all of the changes that the auto-convert does explicitly, which also allows you to (slightly) modify the individual bits to account for anything out of the ordinary.

Finally, **writing unrealscript** will allow you to account for anything and everything, but is obviously more complicated.

P.S. If the item is directly buildable one piece at time, no changes are needed 🙂

# The files

As mentioned before, the localization `XComGame.int` file will be your best friend in finding the datanames of the items you want to change. However, the actual changes will not go there - they will need to go into `XComStrategyTuning.ini` (and `XComWeaponTuning.ini`, if you are adapting a primary or secondary weapon item).

The best option is for you to make a dedicated bridge mod where you will be placing those config files. If you can't/don't know how to do that, then you can edit the files in PA or the mod you are adapting, but if the respective mod is ever updated, you risk your changes being overwritten (which would be bad, especially in the middle of a campaign). However, updates won't override files which the original mod doesn't have, so you can create a subfolder and put your files there. **Important**: while the name of the subfolder is irrelevant (although it's a good idea to limit to only English letters, numbers and underscores) the filename (`XComStrategyTuning.ini` and `XComWeaponTuning.ini`) must match exactly, otherwise the game will never even load your "instructions".

Regardless of which exact files you are editing, it's a good idea to always keep PA's `XComStrategyTuning.ini` and `XComWeaponTuning.ini` open as well configs of other bridge mods - referencing an existing working example will help you produce the correct configs of your own.

P.S. Since you will need to work with multiple files, Notepad++ is highly recommended.

# The auto-convert

Follow comments in PA's `XComStrategyTuning.ini`

# Manual approach

## Removing the schematic

First, we need to remove the schematic. To do that, the following is required in `XComStrategyTuning.ini`

```ini
[PrototypeArmoury.PATemplateMods]
+arrKillItems=(ItemName="{SchematicName}")
```

Replace `{SchematicName}` with the dataname of the schematic. Usually it's the same as the dataname of the equipable item plus a `_Schematic` suffix

## Making the item directly buildable

`XComStrategyTuning.ini`:

```ini
[PrototypeArmoury.PATemplateMods]
+arrMakeItemBuildable=(ItemName="{DataName}")
```

Replace `{DataName}` with the name of the equipable item.

## Costs and requirements

Now this next step will vary depending on the type of the item. If it's a primary or secondary weapon, you'll need to go to `XComWeaponTuning.ini`. If it's any other type of item like a grenade, medikit, or armor, you will use `XComStrategyTuning.ini` again. Now that we've made the item buildable in engineering, we need to give it requirements and costs. Create a header line at the bottom of the file like so: `[AssaultRifle_CG X2WeaponTemplate]` the second part of the header depends on the type of the item. Look in your mod's `XComGame.int` to find the correct template type. Underneath the header, create two lines that look something like this:

```ini
Requirements=(RequiredTechs[0]="Coilguns", RequiredEngineeringScore=10, bVisibleIfPersonnelGatesNotMet=true)

Costs=(ResourceCosts[0]=(ItemTemplateName="Supplies", Quantity=18), ResourceCosts[1]=(ItemTemplateName="AlienAlloy", Quantity=3), ResourceCosts[2]=(ItemTemplateName="EleriumDust", Quantity=3))
```

The exact values of the resources will depend on your personal preference. I like to take the original cost of the item and divide by 6. Hopefully the mod you're adapting will have its schematic costs and tech requirements somewhere in its config files so you can copy and paste into here, but that's far from guaranteed. You may need to dig around the script files.

### Difficulty variants

TODO

## Black market

Since the items originally were infinite, there was no point to selling them on the Black Market. Now they are individual, so it's a good idea to set the price that the BM will pay for them in `XComStrategyTuning.ini`:

```ini
[PrototypeArmoury.PATemplateMods]
+arrTradingPostModifiers=(ItemName="{DataName}", NewValue={Price})
```

Replace `{DataName}` with the name of the equipable item. Replace `{Price}` with a whole number (positive integer), e.g. `10`

# Conclusion

TODO: repeat diff items, link to ci wiki for infil values

# A note for mod authors

PA's (and CI's) config structure was designed in a way that would support including it directly into the original mod (which introduces the items) and take effect only when PA is loaded - that way you don't need to branch your code into "vanilla version" and "PA version". Furthermore, we discourage against checking for presence of PA and implementing a manual code change of items to individual build since that would miss out on the global cost multipliers system which automatically adjust the costs for cases when CI is in use and for cases when it's not. For details see https://github.com/WOTCStrategyOverhaul/PrototypeArmoury/blob/0f608dc3740dd3469a671c32d8db799e380654c3/PrototypeArmoury/Config/Items/XComStrategyTuning.ini#L27-L53