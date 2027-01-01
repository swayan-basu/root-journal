# AOC 2026 — Open House

Every personalized phishing email starts with details someone left out in the open—and **Open House** walks through how to spot those clues the way an attacker would.

## Task 1: Introduction

Task 1 (*Everybody Got the Same Email*) covers the virtual environment, AttackBox, and lab target details, so I jumped straight into the recon.

![Open House room overview](https://raw.githubusercontent.com/swayan-basu/root-journal/main/docs/assets/images/day-06/aoc-open_house03.png)

## Task 2: Looking Up Wareville

This room centers on **OSINT (Open-Source Intelligence)**—collecting information that is already public without hacking, breaking in, or crossing legal lines. It's surprisingly easy to do, and hard for the target to notice because you're just reading what's exposed.

Opening the target in Firefox on the AttackBox leads to **The Wareville Gazette** and its `/archive/` directory, where contributor handles and filed reports sit in plain sight.

![Wareville Gazette contributor archive](https://raw.githubusercontent.com/swayan-basu/root-journal/main/docs/assets/images/day-06/aoc-open_house02.png)

A quick note on **robots.txt**: most sites keep this file at the root as a polite note to search engines about what is publicly indexed versus disallowed. Checking the PDF report in the archive ties the handles and metadata together.

![Wareville Gazette Annual Report 2025 PDF](https://raw.githubusercontent.com/swayan-basu/root-journal/main/docs/assets/images/day-06/aoc-open_house01.png)

### Questions & Answers

* **What is the name of the file that tells search engines which pages to skip?**  
  `robots.txt`
* **Which username is stored in the report's metadata?**  
  `/frostwood` *(note: the Contributor Archive lists the byline handle as `jfrostwood`)*
* **Which member of the gazette staff does that username belong to?**  
  `Jamie Frostwood`

## Wrap-Up

That wraps up **Open House**—see you on the next day of Advent of Cyber 2026.
```
