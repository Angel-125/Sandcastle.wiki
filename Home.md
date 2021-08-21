Welcome to the Sandcastle wiki!
Sandcastle is a mod for Kerbal Space Program that adds the ability to 3D print stock inventory cargo parts using local resources. Out of the box it prints parts from Ore, but it offers powerful configuration options such as requirements for unique resources, environmental conditions, and even other parts that serve as components.

On this page:

[Adding The 3D Printer And Recycler To Your Part](#adding-the-3d-printer-and-recycler-to-your-part)

[Defining A Materials List For A Part Category](#defining-a-materials-list-for-a-part-category)

[Defining Resource Requirements For A Tech Node](#defining-resource-requirements-for-a-tech-node)

[Defining A Global Parts Blacklist](#defining-a-global-parts-blacklist)

[Sample Part Config: Printing Hidden Parts](#sample-part-config:-printing-hidden-parts)

[Sample Part Config: Print Parts That Need Special Resources](#sample-part-config:-print-parts-that-need-special-resources)


# Adding The 3D Printer And Recycler To Your Part
To add the 3D Printer to your part, here is a sample config node:
```
	MODULE
	{
		name = WBIPrintShop

		// The maximum volume that the printer can print, in liters. Set to less than 0 for no restrictions.
		maxPrintVolume = 200

		// The number of resource units per second that the printer can print.
		printSpeedUSec = 1

		// Flag to indicate whether or not to allow specialists to improve the print speed. 
		// Exactly how the specialist does that is a trade secret.
		UseSpecialistBonus = true

		// Per experience rating, how much to improve the print speed by.
		// The print shop part must have crew capacity.
		SpecialistBonus = 0.05

		// The skill required to improve the print speed.
		ExperienceEffect = "ConverterSkill"

		// Name of the effect to play from the part's EFFECTS node when the printer is running.
//		runningEffect = 

		// The printer itself may require one or more resources in order to operate.
		// You can also use INPUT_RESOURCE in place of RESOURCE, but the other fields remain the same.		
		// It's possible to have some kind of OUTPUT_RESOURCE as well, but we just use the stock resources.
		RESOURCE
		{
			name = ElectricCharge
			rate = 5
		}

		// Normally, 3D printers can print from any category, but you can create specialized printers
		// that can only print from one or more categories. To do so, simply specify a CATEGORY_WHITELIST
		// and one or more whitelistedCategory entries.
//		CATEGORY_WHITELIST
//		{
//			whitelistedCategory = Pods
//			whitelistedCategory = Electrical
//			whitelistedCategory = none
//		}

		// Normally, 3D printers can print any part that fits in its maxPrintVolume, but you can create specialized printers
		// that can only print one or more parts. To do so, simply specify a PARTS_WHITELIST and one or more whitelistedPart entries.
		// Parts on the whitelist can be printed even if they show up on the global PARTS_BLACKLIST.
//		PARTS_WHITELIST
//		{
//			whitelistedPart = batteryPack
//			whitelistedPart = probeCoreCube
//		}

		// Normally, 3D printers can print any part that fits in its maxPrintVolume, but you can create specialized printers
		// that are incapable of printing parts on this list. To do so, simply specify a PARTS_BLACKLIST and one or more blacklistedPart entries.
//		PARTS_BLACKLIST
//		{
//			blacklistedPart = whoopieCushions
//			blacklistedPart = boomerangFish
//		}
	}
```
To add the recycler:
```
	MODULE
	{
		name = WBICargoRecycler
		
		// The number of units of a resource to recycle per second.
		recycleSpeedUSec = 0.5

		// What percentage of the resources that can be recycled.
		recyclePercentage = 0.45

		// Flag to indicate whether or not to allow specialists to improve the recycle speed. 
		// Exactly how the specialist does that is a trade secret.
		UseSpecialistBonus = true

		// Per experience rating, how much to improve the recycle speed by.
		// The recycler part must have crew capacity.
		SpecialistBonus = 0.05

		// The skill required to improve the recycling speed.
		ExperienceEffect = "ConverterSkill"

		// Name of the effect to play from the part's EFFECTS node when the recycler is running.
//		runningEffect = 

		// The recycler itself may require one or more resources in order to operate.
		// You can also use INPUT_RESOURCE in place of RESOURCE, but the other fields remain the same.		
		// It's possible to have some kind of OUTPUT_RESOURCE as well, but we just use the stock resources.
		RESOURCE
		{
			name = ElectricCharge
			rate = 5
		}
	}
```
# Defining A Materials List For A Part Category
```
// A materials list specifies what resources it takes to produce a new part. 
// This doesn't take into account the resources needed to run the print shop itself.
MATERIALS_LIST
{
	// Name of the materials list. This should correspond to the part categories:
	// Aero, Cargo, Communication, Control, Coupling, Electrical, Engine, FuelTank, Ground, none, Payload, Pods, Robotics, Science, Structural, Thermal, Utility
	// The default category is named Default. The default category is used if there is no MATERIALS_LIST provided for the part's category.
	// NOTE: The category called "none" shows up in the GUI as "Special"
	name = Default

	// You can specify one or more RESOURCE nodes for the materials list.
	// By default, Sandcastle uses Ore as its resource requirement, but you can specify one or more different resources if desired.
	// NOTE: If you specify more than one RESOURCE, the sum of each resource's rate must be equal to or greater than 1.
	// If that's not the case then Sandbox will add Ore as a resource until the sum of each resource's rate equals 1.
	RESOURCE
	{
		// Name of the required resource.
		name = Ore

		// The multiplier to use when calculating how much of the resource is required to print the part.
		// The exact amount of resource needed depends upon the part mass, the resource density, and the multiplier.
		// The equation is: amountRequired = (partMass / resourceDensity) * rate
		// The multiplier cannot be less than 1. A value greater than 1 represents the resource that's wasted during construction.
		// Since Ore is a generic resource, it has a bunch of useless bits in it, so it generates more waste.
		rate = 1.5
	}
}
```
# Defining Resource Requirements For A Tech Node
```
// In addition to the standard materials, any parts in the specified tech node may require additional resources.
// Out of the box, Sandcastle only uses stock resources, so this node would only be used when the mod has been patched to use custom resources.
//TECH_NODE_MATERIALS
{
	// Name of the tech node
	name = unifiedFieldTheory

	// One or more resources
	RESOURCE
	{
		name = RubberChickens
		rate = 5
	}
}
```
# Defining A Global Parts Blacklist
```
// Blacklist the TD Blanket and GN Black Box so that they MUST be sent from the VAB/SPH
// NOTE: You don't need one single global PARTS_BLACKLIST. You can define as many global PARTS_BLACKLIST nodes as you'd like, and Sandcastle will read all of them.
PARTS_BLACKLIST
{
	blacklistedPart = wbiTDBlanket
	blacklistedPart = wbiGNBlackBox
}
```
# Sample Part Config: Printing Hidden Parts
This example shows how to hide a part from the VAB/SPH parts catalog but still allow it to be printed from a 3D printer. It also demonstrates how to add other parts as requirements.
```
// We're going to modify the GND-00 Gravitic Engine so that it can only be made in space. It requires specialized components, some of which can't be 3D printed,
// and others that can only be 3D printed.
@PART[wbiGND00]:NEEDS[Sandcastle]
{
	// Hide the part from the VAB/SPH so that it can only be printed from a 3D printer.
	category = none
	TechHidden = true

	// Make sure that the part can be printed from a 3D printer. It will show up in the printer's "Special" part category.
	canPrintHiddenPart = true

	// The GND-00 Gravitic Engine requires a TD Blanket, a GN Black Box, and a GN Furnce in order to be printed. If your vessel
	// doesn't have these parts in the inventory, then the GND-00 Gravitic Engine can't be printed.
	REQUIRED_COMPONENT
	{
		name = wbiTDBlanket
		// Remmeber, amount = 1 is the default, so we don't have to include it.
	}
	REQUIRED_COMPONENT
	{
		name = wbiGNBlackBox
		amount = 2
	}
	REQUIRED_COMPONENT
	{
		name = wbiGNFurnace
	}
}
```
# Sample Part Config: Print Parts That Need Special Resources
In this example, we have a part that's hidden from the VAB/SPH, and it needs special conditions and resources to be printed.
```
// The GN Furnace can't be bought in the VAB/SPH, but it can be printed.
// Here, we are defining the part- but only if Sandcastle is installed.
PART:NEEDS[Sandcastle]
{
	name = wbiGNFurnace

	// The GN Furnace can only be made in a high gravity environment and in a vacuum- like, say, on Tylo...
	minimumGravity = 9.81
	minimumPressure = 0

	// You can specify one or more specialized resources to print the part.
	// Make sure that the sum of all the "rate" fields for every PRINT_RESOURCE you add is equal to or greater than 1.
	PRINT_RESOURCE
	{
		name = MetallicHydrogen
		rate = 1.01
	}

	// ...And so on with the other config file entries for a typical KSP part...
}
```