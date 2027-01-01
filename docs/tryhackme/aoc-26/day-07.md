# AOC 2026 — hLLM Alone

This room is all about AI agents—how to chat with them, spot where they can go wrong, and use them to analyze emails and defend systems. Tagline: *"Find out how Large Language Models generate text, and use one yourself."*[cite: 18]

## Task 1: Introduction

Task 1 sets up the AI agents you'll run into during the room:

* **ELF (Everyday Language Friend)**
* **AIDE (AI Investigation and Detection Agent)**

Check the box and head into Task 2.

![hLLM Alone room overview](https://raw.githubusercontent.com/swayan-basu/root-journal/main/docs/assets/images/day-07/aoc-hLLM_alone01.png)

## Task 2: The Machine Behind the Message

After the personalized phishing wave emptied the town in a single morning, this task walks through how LLMs actually generate text—next-token prediction and the transformer architecture—before putting ELF to work.

### Questions & Answers

* **What does an LLM predict at each step to generate its output?**  
  `Next-token`
* **What do we call it when an LLM produces something that sounds correct but is actually wrong?**  
  `Hallucination`
* **Ask ELF: "How does next-token prediction work?" ELF ends its explanation with a specific phrase. What is it?**  
  `one token at a time`

## Task 3: Email Analysis & Security Research

Now **AIDE** steps in for email triage—one of the simplest tasks an LLM can assist with—and then for security research as you work through securing the lighthouse sensor.

![Defending Wareville Harbour with LLMs](https://raw.githubusercontent.com/swayan-basu/root-journal/main/docs/assets/images/day-07/aoc-hLLM_alone02.png)

### Questions & Answers

* **Follow the steps in the LLM for Email Analysis section. What suspicious URL did AIDE highlight in the email?**  
  `https://tbfc-holiday-2026.thm/confirm`
* **AIDE confirmed the sender email is suspicious. What attack has been used to make the sender look trusted?**  
  `Typosquatting`
* **Follow the steps in the LLM for Security Research section and dig deeper. What flag did you get after learning how to secure the lighthouse sensor?**  
  `THM{lig****red!}` *(placeholder note: I'll paste/confirm the final flag after the AOC event ends)*

## Wrap-Up

That wraps up **hLLM Alone**—solid reminder to pair LLM helpers with real verification when triaging links and defending infrastructure.
