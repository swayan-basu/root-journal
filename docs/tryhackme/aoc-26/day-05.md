# AOC 2026 — /home Alone

Another day in **Advent of Cyber 2026** brings us to **/home Alone**, where we hop on the Linux CLI to look around the system and uncover an old secret.

## Task 1: Introduction

Task 1 covers the room intro and credentials, so I jumped straight into the machine and headed to Task 2.

![/home Alone room overview](https://raw.githubusercontent.com/swayan-basu/root-journal/main/docs/assets/images/day-05/aoc-home_alone02.png)

## Task 2: Old Ghosts

This task walks through essential Linux commands for orienting yourself on a box:

* `pwd` — print the working directory
* `ls` — list files and directories
* `whoami` — show the current username
* `hostname` — print the system or network host name
* `uptime` — show how long the system has been running since boot
* `cat` — print the contents of a file
* `lsb_release -a` — display Linux distribution details
* `free -h` — show memory usage in human-readable format
* `df -h` — show disk space usage in human-readable format
* `systemctl status <service_name>` — check whether a service is active, running, or disabled

Checking `call-ecto1.sh` with `cat` reveals the flag trigger inside the script.

![Inspecting call-ecto1.sh in the terminal](https://raw.githubusercontent.com/swayan-basu/root-journal/main/docs/assets/images/day-05/aoc-home_alone04.png)

### Questions & Answers

* **What is the secret revealed in the script file?**  
  <details>
  <summary>Click to reveal flag</summary>
  `THM{m3rry_chr1stm4s_mcsk1dy}`
  </details>
  
## Task 4: Wrap-Up

Nothing left to run here—McSkidy finishes logging the machine details, still carrying a bit of sadness from what turned up.
