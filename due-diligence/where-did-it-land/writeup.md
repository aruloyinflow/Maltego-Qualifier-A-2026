# Where Did It Land?

**Category:** Due Diligence · **Points:** 300

**Provided:** A photograph of an aircraft in flight

**Goal:** Find the airport where it was on 11 February 2025 at about 11:00 UTC

## Challenge Overview
During the investigation into a suspect’s movements, authorities uncovered a photograph of an
aircraft believed to be connected to the suspect’s travel. The task is to identify the aircraft, trace its
movements with open-source aviation intelligence, and give the airport code for where it was at
around 11:00 UTC on 11 February 2025.

Flag format: Only the airport code is submitted, in the form flag{ABC}.
![The challenge page, with the question boxed in red.](figure-1.png)

*The challenge page, with the question boxed in red.*

## Analysing the Image
Key observations from the image:

• Airline: Air Canada titles on the fuselage and a red maple leaf on the tail.

• Aircraft: a twin-engine wide-body with the serrated engine nacelles typical of the Boeing 787.

• Source: a Planespotters.net watermark, which suggests the photo is listed there.
![Airline titles (red box) and the maple leaf on the tail (red circle).](figure-2.png)

*Airline titles (red box) and the maple leaf on the tail (red circle).*

Tools used: Reverse image search, Planespotters.net, ADS-B Exchange.

## Methodology
A reverse image search matched the photo to a Planespotters.net entry: an Air Canada Boeing
787-8 Dreamliner with registration C-GHQQ.
![Reverse image search result showing the registration.](figure-3.png)

*Reverse image search result showing the registration.*

I searched C-GHQQ on ADS-B Exchange, opened the history for 11 February 2025 and moved to
around 11:00 UTC. At 11:00:41 the aircraft (flight ACA1284) was at 3,275 ft, descending over
Toronto on its way into Toronto Pearson International Airport (YYZ).
![Flight trace with the date, time, aircraft details, position and airport marked.](figure-4.png)

*Flight trace with the date, time, aircraft details, position and airport marked.*

## Getting the Flag
The airport code for Toronto Pearson is YYZ.

Flag:```flag{YYZ}```

## Takeaways
• The registration is the key pivot: once found, the aircraft’s history can be traced.

• Photo databases often list the registration alongside the image.

• Flight times are in UTC, so set the date and time in UTC and read the whole track.
