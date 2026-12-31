# Advent of Cyber 2026 — Day 02: Who's Home?

- **Platform:** TryHackMe (Advent of Cyber 2026)
- **Room:** Who's Home? (30 min)
- **Status:** Completed (100%)

![Who's Home? Room Overview](https://raw.githubusercontent.com/swayan-basu/root-journal/main/docs/assets/images/day-02/aoc-who_home01.png)

## Overview

In Day 2, McSkidy investigates signs of activity inside Wareville's SOC by reviewing operating system fundamentals, local user accounts, and security logs to spot an unauthorized account. The room also includes a quick walkthrough video from NetworkChuck.

## Tasks 1–3: Getting Started

- **Task 1 & Task 2 (Prizes & How to Use TryHackMe):** Covers the Advent of Cyber prize details and a short orientation to navigating TryHackMe rooms.
- **Task 3 (Join Our Community):** Links to the TryHackMe Discord and swag details; check the box to mark it complete and continue.

![Tasks 2 to 4 Overview](https://raw.githubusercontent.com/swayan-basu/root-journal/main/docs/assets/images/day-02/aoc-who_home02.png)

## Task 4: Setting the Scene

Hardware cannot do much on its own without software coordinating it—that role belongs to the **operating system (OS)**, which manages access, tracks user accounts, and mediates between users and hardware (with Wareville's workstation running ElfOS, closely mirroring Windows concepts).

![Task 4 Operating Systems](https://raw.githubusercontent.com/swayan-basu/root-journal/main/docs/assets/images/day-02/aoc-who_home05.png)

- **What tells hardware what to do?**  
  `operating system`

## Task 5: Keys to the Workshop

This task introduces account types (such as standard, administrator, and guest accounts) and **Event Viewer**, which acts as a system log recording important events with specific Event IDs.

| Question | Answer |
| :--- | :--- |
| Which group gives an account full control of a Windows machine? | `Administrators` |
| Which tool shows a record of events on a Windows machine? | `Event Viewer` |
| What Event ID shows a successful login? | `4624` |

## Task 6: The Uninvited Guest

Open the lab view (`View Site`) and inspect both **Event Viewer** and **Local Users and Groups**:

1. **Check Event Viewer (`Security` log):** Look for account creation events (**Event ID 4720**). In the logs, `Administrator` created a new account named `betti_user` (`ElfOS-Security-Auditing`).
2. **Verify Local Users and Groups:** Compare the accounts against known staff (`vihari` as IT Lead, `buzz`, `holly` in Town Records, `McSkidy_Admin` as SOC Lead, and `svc_backup`). `betti_user` (*Betti Dangs*) stands out without a legitimate role description.
3. **Contain the account:** Disable `betti_user` to lock the unauthorized account out and retrieve the flag.

![Event Viewer Security Logs](https://raw.githubusercontent.com/swayan-basu/root-journal/main/docs/assets/images/day-02/aoc-who_home03.png)

![Local Users and Groups](https://raw.githubusercontent.com/swayan-basu/root-journal/main/docs/assets/images/day-02/aoc-who_home04.png)

<details>
<summary>Account disabled screenshot (contains flag)</summary>

![Account Disabled Flag](https://raw.githubusercontent.com/swayan-basu/root-journal/main/docs/assets/images/day-02/aoc-who_home06.png)

</details>

### Answers

- **Who is the employee of the month?** `Vihari`
- **Who is the new intern?** `Buzz`
- **What is the flag you receive after disabling the imposter's account?**
  <details>
  <summary>Click to reveal flag</summary>

  `THM{b3tt1_d4ngs_l0ck3d_0ut}`

  </details>
