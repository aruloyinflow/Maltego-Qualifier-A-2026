# Identify the Aircraft

**Category:** Maritime · **Points:** 140

**Provided:** An intercepted aviation signal string

**Goal:** Determine the complete aircraft model

## Challenge Overview
We are investigating an aviation signal intercepted by the team. The task is to extract the aircraft
identifier from it and use public aviation databases to determine the complete aircraft model. In the
flag, special characters and parentheses are removed and words are separated by underscores.
Flag format: The flag is the complete aircraft model, with special characters and parentheses
removed and words separated by underscores. For example, a Beechcraft King Air 200(LS) is
written as flag{Beechcraft_King_Air_200_LS}.
![The challenge page, with the signal string boxed in red.](figure-1.png)

*The challenge page, with the signal string boxed in red.*

## Analysing the Signal
The string /QUKAXBA.ADS.G-VIIW0301072498E7FD3D0021B4DA9F7EC2 has the form of an
ADS-C message sent over the aircraft data link (ACARS):

• /QUKAXBA: the ground station address.

• ADS: the message type.

• .G-VIIW: the aircraft registration (G is the UK prefix).

• 0301072498E7FD3D0021B4DA9F: encoded report data.

• 7EC2: the checksum, which checks out for this message.

Tools used: Flightradar24.

## Methodology
Decoding the signal gave me the aircraft registration, G-VIIW. I searched it on Flightradar24, which
showed a British Airways aircraft, a Boeing 777-236(ER).
![Flightradar24 result for G-VIIW: registration and aircraft model.](figure-2.png)

*Flightradar24 result for G-VIIW: registration and aircraft model.*

## Getting the Flag
I removed the hyphen and parentheses from the model name and joined the parts with
underscores.

Flag:
flag{BOEING_777_236_ER}

## Takeaways
• Look for readable text inside a signal string; the registration was visible in plain form.

• A registration is enough to find the exact model in a public flight database.

• Use the full model variant, not just the short type code (B772).
