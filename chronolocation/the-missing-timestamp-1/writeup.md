# The Missing Timestamp - 1

**Category:** Chronolocation · **Points:** 100

**Provided:** A photograph of a busy town square

**Goal:** Find the geographical coordinates of the location

## Challenge Overview
We play an intelligence operative in an underground spy network. A field agent has secretly shared
a photograph, and the first objective is to work out the coordinates of the location from clues such
as architecture, terrain, vegetation, roads and landmarks. The required coordinate format is 1.234,
2.234, so the flag is flag{1.234_2.234}.

Flag format: The required coordinate format is 1.234, 2.234, that is, latitude and longitude to three
decimal places. In the flag the two values are joined by an underscore: flag{1.234_2.234}.


![The challenge page and the provided photograph.](figure-1.png)

*The challenge page and the provided photograph.*

## Analysing the Image
Key observations from the image:

• Terrain: a wide, cobblestone-paved town square.

• Architecture: European-style stone and multi-storey buildings around the square.

• Vegetation: a few trees with yellow-brown leaves, suggesting late summer or autumn.

• Landmark: a tall statue monument surrounded by an iron fence and flower baskets.

• Other clues: a crowded market with stalls and vans, and a marked doorway at the top of the
photo.

Tools used: Google reverse image search, Google Earth, Google Maps (Street View).

## Methodology
I started with a reverse image search of the photograph. It pointed to Schoenmarkt square in
Mechelen, Belgium, and linked to a Schoenmarkt live cam showing the same monument.

![Reverse image search identifying Schoenmarkt, Mechelen (red boxes).](figure-2.png)

*Reverse image search identifying Schoenmarkt, Mechelen (red boxes).*

A clearer frame of the view shows the statue monument (circled) and the target doorway (boxed) in
more detail.

![The statue monument (red circle) and the marked door (red box).](figure-3.png)

*The statue monument (red circle) and the marked door (red box).*

Next, I searched for the square and explored the area from above, then entered Street View.

![Schoenmarkt (red circle) in Google Earth, next to Grote Markt.](figure-4.png)

*Schoenmarkt (red circle) in Google Earth, next to Grote Markt.*

In Street View I located the specific door marked in the photograph: a pale yellow double door with
black iron hinges, at number 2.

![The matching door (red box) and house number (red circle) in Street View.](figure-5.png)

*The matching door (red box) and house number (red circle) in Street View.*

## Getting the Flag
From Google Maps I took the coordinates of the spot: 51.02810464154641, 4.47924223185028.
Rounding both to three decimal places gave 51.028, 4.479.

Flag: ```flag{51.028_4.479}```

## Takeaways
• Reverse image search is a quick first step when a photo has a distinctive monument.

• Public live cams can reveal where a photo was captured from.

• Small details, such as a particular door, help pin down exact coordinates in Street View.

• Always check the required decimal precision before submitting.
