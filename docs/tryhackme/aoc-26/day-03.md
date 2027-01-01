# AOC 2026 — Key Under the Mat

TryHackMe's biggest event of the year, **Advent of Cyber 2026**, kicks off password defense with **Key Under the Mat**. Below is my walkthrough, notes, answers, and quick tips for clearing the mini-games.

## Task 1: Introduction

The **Key Under the Mat** room opens with an incident story: unauthorized access was confirmed on **SleighTrack** inside McSkidy's SOC dashboard. Since SleighTrack is Warrenville's most critical gift-tracking system, an intruder accessing elf accounts and altering shipment routes across three regions put Christmas deliveries in serious trouble.

Once McSkidy started investigating, the root cause was painfully obvious—terrible passwords. Before the team can draft training policies for every elf in Warrenville, we need to understand why those passwords failed and what actually makes one strong.

## Task 2: What Makes a Password Weak

We still pick easy passwords and reuse them across sites because it feels convenient in daily life—in cybersecurity, that is a disaster. Anything easy for a human to remember is usually easy for an attacker to crack using brute force, dictionary attacks, or credential stuffing.

A weak password like `name1233` or `crettive658` takes minimal effort to guess or automate against.

![Weak passwords and attacker methods](https://raw.githubusercontent.com/swayan-basu/root-journal/main/docs/assets/images/day-03/aoc-key-under_mat01.png)

### Questions & Answers

* **Which attacker technique reuses the same leaked password across multiple services?**  
  `Credential stuffing`
* **What is the name of the error users make when they create passwords such as `qwerty` or `tyuiop`?**  
  `Keyboard walk pattern`

## Task 3: A Password Nobody Can Guess

A strong password rests on three pillars: **length**, **complexity**, and **uniqueness**.

* **Length:** Minimum **16 characters** (longer beats clever tricks).
* **Complexity:** Mix of uppercase, lowercase, numbers, and symbols (`A-Z!@#$`) for higher entropy.
* **Uniqueness:** **1 password = 1 account**. Reusing a password multiplies your blast radius.

Example format: `m4-T4"suy0}9@3!Gh#.<`

![Strong password pillars](https://raw.githubusercontent.com/swayan-basu/root-journal/main/docs/assets/images/day-03/aoc-key-under_mat02.png)

### Questions & Answers

* **What is the most important best practice you should use in a password?**  
  `Length`

## Task 4: Managing and Protecting Passwords

Remembering unique credentials for every account is rough, which is why people fall back on reuse. A **password manager** solves that by storing encrypted vaults, generating strong unique passwords, autofilling on legitimate sites, reducing reuse, and flagging breaches. Examples include **1Password**, **KeePass**, and **Bitwarden**.

![Password manager benefits](https://raw.githubusercontent.com/swayan-basu/root-journal/main/docs/assets/images/day-03/aoc-key-under_mat05.png)

### Multi-Factor Authentication (MFA)

Even a rock-solid password is still **something you know**, and anything you know can be phished or leaked. MFA closes that gap by combining two or more independent factors:

* **Something you know:** Password or PIN
* **Something you have:** Phone, authenticator app (Google Authenticator, Microsoft Authenticator), or hardware key
* **Something you are:** Fingerprint or face

![Multi-factor authentication flow](https://raw.githubusercontent.com/swayan-basu/root-journal/main/docs/assets/images/day-03/aoc-key-under_mat06.png)

### Questions & Answers

* **What is the name of the password you can't forget when you are using a password manager?**  
  `Master password`

## Task 5: Save Wareville Passwords (PASSSEC)

This section puts everything into practice inside the **PASSSEC** arcade—three short missions showing how attackers exploit weak habits and how defenders shut them down.

![PASSSEC arcade mission select](https://raw.githubusercontent.com/swayan-basu/root-journal/main/docs/assets/images/day-03/aoc-key-under_mat12.png)

### Mission Tips

1. **The Break-In:** Watch how predictable defaults and checklists fail first, then follow the guided steps to finish the run.
2. **The Stalker's Notebook:** Treat social posts like OSINT clues—pets, anniversaries, and hobbies often show up in passwords (for example, spotting `Milo` and `2019` on Elf Priya K.'s profile).
3. **The Spare Key:** Focus on containment—locking down reused credentials with a password manager and enabling MFA stops account takeovers.

### Flags & Answers

| Challenge | Flag | Proof |
| :--- | :--- | :--- |
| **The Break-In** | `THM{Ch3ckl1st_B34ts_H4ck3rs}` | ![The Break-In flag](https://raw.githubusercontent.com/swayan-basu/root-journal/main/docs/assets/images/day-03/aoc-key-under_mat07.png) |
| **The Stalker's Notebook** | `THM{Y0ur_P0st5_4r3_Clu35}` | ![The Stalker's Notebook OSINT clue](https://raw.githubusercontent.com/swayan-basu/root-journal/main/docs/assets/images/day-03/aoc-key-under_mat09.png) · ![The Stalker's Notebook flag](https://raw.githubusercontent.com/swayan-basu/root-journal/main/docs/assets/images/day-03/aoc-key-under_mat10.png) |
| **The Spare Key** | `THM{MFA_St0ps_Br34ch3s}` | ![The Spare Key flag](https://raw.githubusercontent.com/swayan-basu/root-journal/main/docs/assets/images/day-03/aoc-key-under_mat1.png) |[cite: 1, 3, 4, 5]
