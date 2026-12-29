# The Metro Trail

**Category:** Physical Security · **Points:** 234

**Provided:** A photograph of a meal on a table, with printed bills

**Goal:** Identify the metro station used as the point of departure

## Challenge Overview
The intelligence team has shared an image captured outside the hotel where an upcoming
conference is scheduled. Two persons of interest are suspected to have travelled to the venue
using a nearby metro station. The task is to analyse the photograph and identify the station that
most likely served as their point of departure.

Flag format: The flag takes the form flag{METROSTATIONNAME}, where the placeholder is
replaced by the name of the metro station.
![The challenge page; the bills are boxed in red.](figure-1.png)

*The challenge page; the bills are boxed in red.*

## Analysing the Image
Key observations from the image:

• Food: South Indian dishes served on banana leaves.

• Bills: two printed bills on the table, showing a Bangalore address and a GST number.

• Key clue: the GST number 29AAHCE1883H1ZC, which is tied to one registered business (29 is
the code for Karnataka).
![The challenge photograph, with the bills boxed in red.](figure-2.png)

*The challenge photograph, with the bills boxed in red.*
![Close-up of the bill showing the GST number.](figure-3.png)

*Close-up of the bill showing the GST number.*

Tools used: Google Search, KnowYourGST, Google Maps.

## Methodology
I searched the GST number on Google, which led to a KnowYourGST record.
![Google search for the GST number.](figure-4.png)

*Google search for the GST number.*

The record showed Essotto Private Limited, at ITPL BMTC Bus Station, Plot No. 120, EPIP Area,
Bengaluru, Karnataka (560066).
![GST record with the business name and address boxed.](figure-5.png)

*GST record with the business name and address boxed.*

I looked up this address on Google Maps. The nearest metro station was Nallur Halli.
![Nallur Halli metro station beside the Whitefield ITPL bus terminal.](figure-6.png)

*Nallur Halli metro station beside the Whitefield ITPL bus terminal.*

## Getting the Flag
Submitting the station name gave the flag.

Flag:
flag{NALLUR_HALLI}

## Takeaways
• Receipts are rich sources of information: a GST number can lead straight to a business and
its address.

• Check small printed text in a photo, not just the main subject.

• A registered address may differ from a branch address, so confirm it against the bill when
possible.
