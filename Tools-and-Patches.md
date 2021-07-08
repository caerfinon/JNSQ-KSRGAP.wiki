JNSQ-KSRGAP provides patch support for three additional mods.

## Kramax Autopilot Continued

![](https://i.imgur.com/iwapfJZ.png)

Every runway has a Kramax flight plan for both directions of the runway.
All flight plans by default are configured with a 3 degree glide slope. This handles the majority of runway cases. However there are occasions when large pieces of terrain get in the way making the 3 degree slope not only impractical, but often deadly. To that end, flight plans that required a steeper slope to allow for a safe landing have the glide slope appended at the end of their plan names. 

Example:

`KSC ILS 09`  This has the standard 3 degree G/S

`AB Boneyard ILS 09 GS 7.5`  this has a 7.5 degree glide slope on approach (to avoid an inconvenient hill)      

## NavUtilities continued

![](https://i.imgur.com/nqQvIen.png)

As with Kramax, every runway approach has a corresponding profile in NavUtilities. Default values for all markers has also been set.
The shortID identifier for each runway is a combination of its KATA code and its runway number 

The shortID for KSC ILS 09 would be JAA09  

### Kerbin Air Transport Association (KATA) Airport Codes
* JAA - Kerbin Space Center
* JAB - AirBase Boneyard
* JAC - AirBase N32A
* JAD - AirBase N46A
* JAE - AirBase N76A
* JAF - AirBase S00A
* JAG - AirBase S05A
* JAH - AirBase S24A
* JAI - AirBase S28A
* JAJ - AirBase S37A
* JAK - AirBase S72A
* JAL - C. Yeager Airport
* JAM - CMcAuliffe Airport
* JAN - Darude Airport
* JAO - Island Airfield 
* JAP - Welcome Island Airport
* JAQ - Smusgrave Airport
* JAR - VTereshkova Airport
* JAS - YGagarin Airport
* JAT - TSC Airport

## Strategia

All missions offered by Trans Kerbin Airlines have been patched for a **PilotFocus** strategy with **CurrencyOperationByContract** as the effect  
