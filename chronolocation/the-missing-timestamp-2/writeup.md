# The Missing Timestamp - 2

**Category:** Chronolocation · **Points:** 200

**Provided:** The photograph from Part 1; date range 20–22 August

**Goal:** Find the approximate time the photograph was taken

## Challenge Overview
Intelligence indicates that the target entered the marked building shortly after the photograph was
captured, but the CCTV system records no timestamps. The second objective is to determine the
approximate time of the photograph, taken between 20 and 22 August. The answer is a time
window, for example flag{8:00_9:00}.

Flag format: The flag is a time window made of a start and an end time, joined by an underscore.
For example, if the answer is around 8:00 AM to 9:00 AM, the flag is flag{8:00_9:00}.



![The challenge page.](figure-1.png)

*The challenge page.*

## Analysing the Image
The photograph from Part 1 (Schoenmarkt, Mechelen) gives these clues:
![Schoenmarkt on market day; the marked door is boxed in red.](figure-2.png)

*Schoenmarkt on market day; the marked door is boxed in red.*

• Activity: the square is full of market stalls and shoppers.

• Light: bright sunshine with clear shadows, so it is daytime.

Tools used: CTF submission page.

## Methodology
I did not know a method for determining the exact time, so I tested time windows directly. My first
submission was 10:00–11:00, which was not accepted. My second, 11:00–12:00, was correct.

## Getting the Flag
Flag:```flag{11:00_12:00}```

## Takeaways
• Post-solve check: Mechelen holds its market every Saturday morning from 8:00
(visit.mechelen.be). This fits the flag, and points to Saturday 22 August if the photo is from 2026.

• A better approach next time: compare shadow directions with the sun’s position for that date
and place, using a tool such as SunCalc.

• Guessing works only when the checker allows several attempts.
