# The Unknown Hex ID

**Category:** Maritime · **Points:** 140

**Provided:** Hex ID: 8DA0551499091184C00400519503

**Goal:** Find the owner or operator of the aircraft

## Challenge Overview
We have intercepted a hex ID from a signal. It looks like a random hexadecimal string but contains
an identifier linked to an aircraft. The task is to work out what it represents, identify the aircraft, and
use public aviation databases to find who owns or operates it. The flag is the complete name in
uppercase, separated by underscores.

Flag format: The flag takes the form flag{complete_owner_or_operator_name}, in uppercase
letters only, with words separated by underscores. For example, if the operator is Northwest Group
of Airlines, the flag is FLAG{NORTHWEST_GROUP_OF_AIRLINES}.
![The challenge page, with the hex ID boxed in red.](figure-1.png)

*The challenge page, with the hex ID boxed in red.*

## Analysing the Hex ID
The string is 28 hex characters (112 bits), the length of an extended ADS-B (Mode S) message
that aircraft broadcast:

• 8D: downlink format 17, an ADS-B message.

• A05514: the 24-bit ICAO address that identifies the aircraft.

• 99091184C00400: the message data (type code 19, airborne velocity).

• 519503: the parity (checksum) field, which checks out for this message.

Tools used: Flightradar24, ADS-B Exchange.

## Methodology
Decoding the hex ID gave me the aircraft address A05514. I searched this address in
Flightradar24’s aircraft database, which returned one result: registration N120QD, a Pilatus PC-12.
![Searching A05514 in Flightradar24 returns N120QD.](figure-2.png)

*Searching A05514 in Flightradar24 returns N120QD.*
![Flightradar24 aircraft page showing Quest Diagnostics as operator.](figure-3.png)

*Flightradar24 aircraft page showing Quest Diagnostics as operator.*

I then checked the aircraft on ADS-B Exchange, which gave the full name: Quest Diagnostics
Clinical Laboratories Inc.
![ADS-B Exchange record: address, registration and full name.](figure-4.png)

*ADS-B Exchange record: address, registration and full name.*

## Getting the Flag
Writing the full name in uppercase with underscores gave the flag.

Flag:
flag{QUEST_DIAGNOSTICS_CLINICAL_LABORATORIES_INC}

## Takeaways
• A long hex string beginning with 8D is likely an ADS-B message; characters 3 to 8 are the
aircraft address.

• Compare more than one database, since one may give a short name and another the full one.

• Read the flag format carefully: the complete name was required.
