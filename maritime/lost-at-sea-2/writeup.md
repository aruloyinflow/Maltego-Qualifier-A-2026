# Lost at Sea - 2

**Category:** Maritime · **Points:** 100

**Provided:** A satellite image with one vessel circled

**Goal:** Identify the vessel and find its IMO number

## Challenge Overview
The task is to identify the vessel marked in the satellite image and determine its IMO number. The
flag combines the two, for example flag{Atlas_1234567}.
Flag format: The flag is the vessel’s name followed by its IMO number. For example, a vessel
named Atlas with IMO number 1234567 is written as flag{Atlas_1234567}.
![The challenge page, with the task boxed in red.](figure-1.png)

*The challenge page, with the task boxed in red.*

## Analysing the Image
Key observations from the image:
• Target: a ship with a rounded white bow, a red-edged hull and a long open deck at the stern.

• Context: the same scene as Lost at Sea - 1, with Starship Ship 40 floating nearby.

Tools used: CNN news article, MarineTraffic.

## Methodology
The CNN article found in Part 1 has the same satellite image. Its caption names the vessel near
the Starship as the Normand Ranger.
![CNN image with the vessel circled and the caption boxed.](figure-2.png)

*CNN image with the vessel circled and the caption boxed.*

I searched that name on MarineTraffic. The vessel page shows a Norwegian-flagged tug supply
vessel with IMO 9413432.
![MarineTraffic record with the name and IMO number boxed.](figure-3.png)

*MarineTraffic record with the name and IMO number boxed.*

## Getting the Flag
Joining the vessel name and IMO number in the required format gave the flag.

Flag:
flag{NORMAND_RANGER_9413432}

## Takeaways
• Reuse findings from linked challenges: the Part 1 source already answered half of this one.

• An IMO number identifies a ship permanently, even if its name or flag changes.

• Vessel tracking sites show photos that help confirm the match.
