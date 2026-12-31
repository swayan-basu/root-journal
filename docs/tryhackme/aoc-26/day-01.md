# Advent of Cyber 2026 — Day 01: Snow Trail

## Overview
Day 01 sets up the Wareville breach investigation at the TBFC offices, where you follow emails from your digital assistant, process evidence on the right device, and collect five clues for the case file.

![Snow Trail briefing](https://raw.githubusercontent.com/swayan-basu/root-journal/main/docs/assets/images/day-01/aoc-snow_trail01.png)

## Walkthrough

### 1. Phishing Triage & Controls
- Opened the phone inbox and reviewed the holiday-offer email addressed to `mcskidy@tbfc.com` from `rewards@tbfc-holiday...` (domain mismatch / urgency shown).
- Avoided clicking the `Claim My December` link, then followed the on-screen movement tutorial (`WASD`/arrow keys and mouse) to grab hot cocoa and return to the desk.

![Phishing email preview](https://raw.githubusercontent.com/swayan-basu/root-journal/main/docs/assets/images/day-01/aoc-snow_trail02.png)

### 2. Task 1 — Repair 4K Footage
- Sent the large surveillance file to the **Workstation** rather than a lighter device.
- Repaired the video in the processor and recorded the breach timestamp from `CAM 07 - OFFICE` (`2026-12-01 05:43:27`) before adding it to the case file.

![Task 1 device selection](https://raw.githubusercontent.com/swayan-basu/root-journal/main/docs/assets/images/day-01/aoc-snow_trail04.png)
![Repaired CAM 07 footage](https://raw.githubusercontent.com/swayan-basu/root-journal/main/docs/assets/images/day-01/aoc-snow_trail05.png)

### 3. Task 2 — Search Network Logs
- Used the provided search command on `office-server` (`grep "05:43" /var/log/network.log`) to identify the connecting IP (`197.45.82.16`) and added it to the case file.

![Network log search output](https://raw.githubusercontent.com/swayan-basu/root-journal/main/docs/assets/images/day-01/aoc-snow_trail06.png)

### 4. Task 3 — Recover Browser Profile
- Handled the damaged 512 GB SSD recovery flow in the meeting room and inspected `evidence_alias.txt` (`BR-2047`) to recover the alias (`GBies`).

![Task 3 email](https://raw.githubusercontent.com/swayan-basu/root-journal/main/docs/assets/images/day-01/aoc-snow_trail07.png)
![Damaged SSD recovery prompt](https://raw.githubusercontent.com/swayan-basu/root-journal/main/docs/assets/images/day-01/aoc-snow_trail08.png)
![Recovered alias evidence file](https://raw.githubusercontent.com/swayan-basu/root-journal/main/docs/assets/images/day-01/aoc-snow_trail09.png)

### 5. Task 4 & Task 5 — Image Restoration & QR Lead
- Restored `IMG_7783.jpg` in Image Rebuilder, confirmed the Wareville location, and logged it in the case file.
- Reviewed the final QR-code lead tied to shutting down IoT devices before moving on to Day 02.

![Restored Wareville map image](https://raw.githubusercontent.com/swayan-basu/root-journal/main/docs/assets/images/day-01/aoc-snow_trail10.png)

## Evidence Summary

| Clue / Step | Artifact / Source | Key Finding |
| :--- | :--- | :--- |
| Lure check | Email from `rewards@tbfc-holiday...` | Spoofed/suspicious holiday phishing email |
| Task 1 | `CAM 07 - OFFICE` footage | Breach timestamp `2026-12-01 05:43:27` |
| Task 2 | `/var/log/network.log` | IP `197.45.82.16` |
| Task 3 | `evidence_alias.txt` (`BR-2047`) | Alias `GBies` (512 GB SSD recovery) |
| Task 4 | `IMG_7783.jpg` | Wareville location |
| Task 5 | Breach-scene QR code | Hacker lead tied to shutting down IoT devices |
