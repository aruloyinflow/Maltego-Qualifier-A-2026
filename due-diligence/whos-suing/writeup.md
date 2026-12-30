# Who’s Suing?

**Category:** Due Diligence · **Points:** 300

**Provided:** A director’s name: Norberto Baesso Hilario

**Goal:** Name the plaintiff in a lawsuit filed on 19 April 2023

## Challenge Overview
During a corporate due diligence investigation, OSINT investigators found evidence that a
company associated with Norberto Baesso Hilario became involved in legal proceedings during
2023. The task is to identify the civil action and name the plaintiff who filed the lawsuit on 19 April
2023.

Flag format: The flag is the plaintiff’s first, middle and last names, in the form flag{first middle and
last name}. Underscores are not required. For example: flag{John A Smith}.

## Analysing the Challenge
Key observations from the description:

• Starting point: a director’s name, so the company must be found first.

• Filter: a civil action dated 19 April 2023.

• Path: director, then company, then legal notice, then plaintiff.

Tools used: OpenCorporates, Google dorking, translation.

## Methodology
I searched for Norberto Baesso Hilario on OpenCorporates, which showed that he is a managing
partner of KOPSCH CONFECCOES EIRELI in Brazil.


![OpenCorporates officer search linking the director to KOPSCH.](figure-1.png)

*OpenCorporates officer search linking the director to KOPSCH.*

I then searched Google for “KOPSCH CONFECCOES” “2023”. This led to a publicly available PDF
in Portuguese. Searching it for “KOPSCH” took me to a court notice, which I translated into
English.

The notice concerns case 1009449-49.2023.8.26.0554 at the 4th Civil Court of Santo André, São
Paulo. The action, filed on 19/04/2023, asks for a declaration that a debt does not exist, plus moral
damages. The plaintiff is **ELAINE ROSA GAMA CAMPOI MEI.**


![The court notice, with the company and plaintiff boxed (cropped; email addresses blurred).](figure-2.png)

*The court notice, with the company and plaintiff boxed (cropped; email addresses blurred).*

## Getting the Flag
Submitting the plaintiff’s full name gave the flag.

Flag:```flag{ELAINE ROSA GAMA CAMPOI MEI}```

## Takeaways
• Company registries link people to businesses and give the next search term.

• Exact-phrase searches in quotation marks can surface legal notices in PDF files.

• Match the filing date and case details, not just the company name.
