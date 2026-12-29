# Lost at Sea - 1

**Category:** Maritime · **Points:** 100

**Provided:** A satellite image of objects in the open ocean

**Goal:** Identify the object inside the red square

## Challenge Overview
We are an intelligence analyst who has received a high-resolution satellite image showing
unidentified objects in the open ocean. The task is to use OSINT techniques to identify the object in
the red square, giving its type or name and its number, for example flag{Submarine_23}.
Flag format: The flag includes the object’s type or name and its associated number, joined by an
underscore. For example, an object identified as Submarine 23 is written as flag{Submarine_23}.
![The challenge page and satellite image.](figure-1.png)

*The challenge page and satellite image.*

## Analysing the Image
Key observations from the image:

• Target: a long, dark cylindrical object floating low in the water, narrowing to a point at one end.

• Nearby: a larger ship with a red-edged deck and a small boat close to the object.

• Setting: open ocean with no land in view.
![The target object inside the red square.](figure-2.png)

*The target object inside the red square.*

Tools used: Reverse image search, CNN news article.

## Methodology
A reverse image search led to a CNN article about the recovery of a SpaceX Starship in the Indian
Ocean, which carried the same satellite image. The article identified the object as Ship 40, the
Starship upper stage.
![The CNN article: headline and caption boxed, target circled.](figure-3.png)

*The CNN article: headline and caption boxed, target circled.*
![The line in the CNN article that names Ship 40.](figure-4.png)

*The line in the CNN article that names Ship 40.*

Source: CNN article on the Starship recovery

## Getting the Flag
Writing the name and number in the required format gave the flag.

Flag:
flag{SHIP_40}

## Takeaways
• Unusual satellite scenes are often newsworthy, so a reverse image search can find the
original story quickly.

• Read the article text as well as the headline to get the exact name and number.

• Image captions can name other objects in the scene, which may help with follow-up challenges.
