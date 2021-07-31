# Adjusting modded items to be built individually

## Step 1:
Find the Config folder in Prototype Armoury's mod directory. Inside that, open Items folder and there open up XComInfiltration.ini and XComStrategyTuning.ini. If you are adapting a primary or secondary weapon item, you'll also need XComWeaponTuning. To better handle multiple text files at once, I highly recommend installing Notepad++.

## Step 2:
Open up the files of the mod you are adapting and find the datanames of the item you want to make finite. The location of the datanames can be most easily found inside Localization/XComGame.int. You can find them by looking for lines that have square brackets (what we call header lines), for example `[AssaultRifle_CG X2WeaponTemplate]`. In that case, AssaultRifle_CG is the dataname. The actual name the player sees will be somewhere below the header line - here, this is the dataname for the Coil Rifle from Long War 2.

## Step 3:
Inside XComStrategyTuning.ini, find the header `[PrototypeArmoury.PATemplateMods]`. Underneath it, you should see massive blocks of lines that are all similar to each other. One block consists of `+arrMakeItemBuildable=` lines. In our example, we are going to add a line to this block like so: `+arrMakeItemBuildable=(ItemName="AssaultRifle_CG")`. There's another block of different code, `+arrKillItems=`. We're going to do the same here, but this time add `_Schematic` onto the end of the dataname: `+arrKillItems=(ItemName="AssaultRifle_CG_Schematic")`. What these commands do is signal to Prototype Armoury two things; that you want the item attached to this dataname to be built in engineering and that you want the schematic attached to this dataname to die and not show up.

## Step 4:
Now this next step will vary depending on the type of the item. If it's a primary or secondary weapon, you'll need to go to XComWeaponTuning. If it's any other type of item like a grenade, medikit, or armor, you will use XComStrategyTuning again. Now that we've made the item buildable in engineering, we need to give it requirements and costs. Create a header line at the bottom of the file like so: `[AssaultRifle_CG X2WeaponTemplate]` the second part of the header depends on the type of the item. Look in your mod's XComGame.int to find the correct template type. Underneath the header, create two lines that look something like this:

`Requirements=(RequiredTechs[0]="Coilguns", RequiredEngineeringScore=10, bVisibleIfPersonnelGatesNotMet=true)`

`Costs=(ResourceCosts[0]=(ItemTemplateName="Supplies", Quantity=18), ResourceCosts[1]=(ItemTemplateName="AlienAlloy", Quantity=3), ResourceCosts[2]=(ItemTemplateName="EleriumDust", Quantity=3))`

The exact values of the resources will depend on your personal preference. I like to take the original cost of the item and divide by 6. Hopefully the mod you're adapting will have its schematic costs and tech requirements somewhere in its config files so you can copy and paste into here, but that's far from guaranteed. You may need to dig around the script files.

## Step 5:
See `Configuring infiltration values` section.

## Conclusion
That's basically it, you just need to repeat steps 2 to 5 with every item you wish to adapt. The hardest part is finding the correct datanames for everything, which requires a bunch of research of the mod you're adapting. Best of luck!