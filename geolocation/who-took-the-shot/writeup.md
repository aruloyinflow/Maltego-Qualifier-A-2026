# Who Took the Shot?

**Category:** Geolocation · **Points:** 140

**Provided:** A photograph of a stone ruin in a grazing field

**Goal:** Name the user who uploaded the picture to Google Maps

## Challenge Overview
During an OSINT investigation, analysts found a photograph believed to be connected to a
suspect’s movements. The same image may have been uploaded publicly to Google Maps. The
task is to find the name of the user who uploaded it, in the format flag{first_last}.
Flag format: The flag takes the form flag{first_last}: the contributor’s first and last names, joined by
an underscore.


![The challenge page, with the question boxed in red.](figure-1.png)

*The challenge page, with the question boxed in red.*

## Analysing the Image
Key observations from the image:

• Landmark: a tall, broken stone wall with low foundations beside it, the remains of an old
building.

• Detail: a wooden cross against the wall, hinting at a former church.

• Surroundings: a grass pasture with grazing cattle and a forest behind.

• Season: orange and bare trees suggest autumn.


![The challenge photograph, with the ruin boxed in red.](figure-2.png)

*The challenge photograph, with the ruin boxed in red.*

Tools used: Reverse image search, Google Maps.

## Methodology
A reverse image search identified the location as Kirchenruine Malliehagen (a church ruin). I
searched that name on Google Maps, looked through the uploaded photos and found the exact
same picture, posted two years earlier by **Martina Simon.**


![The matching Google Maps photo and contributor name (profile picture blurred).](figure-3.png)

*The matching Google Maps photo and contributor name (profile picture blurred).*

## Getting the Flag
Writing the contributor’s name in the required format gave the flag.

Flag:```flag{Martina_Simon}```

## Takeaways
• Identify the place first, then search its user-uploaded photos.

• Compare framing, cattle positions and lighting to confirm an exact match, not just the same
place.

• Public map photos carry the contributor’s name, so think about this before uploading your own.
