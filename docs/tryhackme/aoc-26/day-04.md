# AOC 2026 — Gone Phishing

**Advent of Cyber 2026 · Day 04** is all about phishing—how it manipulates people instead of breaking firewalls, and how a quick verification habit stops it.

## Task 1: Introduction

At the TBFC SOC, **McSkidy** is standing alone against a wave of malicious traffic hitting the town's infrastructure. Wareville is practically deserted after residents—from police officers to bank tellers—fell for a personalized email promising a fully funded December vacation.

No firewalls were breached; one convincing scam cleared out the town. That's the whole point of this room: phishing succeeds by targeting busy, trusting humans.

![Gone Phishing room overview](https://raw.githubusercontent.com/swayan-basu/root-journal/main/docs/assets/images/day-04/aoc-gone_phising01.png)

## Task 2: Why Phishing Works

Phishing isn't classic hacking—it's persuasion. It uses email to nudge a person into clicking a link, entering credentials, or approving a payment. The real target is always the **person**, making it a form of **social engineering**.

> **Persuasion levers behind the scam**
> * **Authority:** Claims to come from your own employer, so people naturally comply.
> * **A tempting offer:** A paid December off lowers your guard because you *want* it to be real.
> * **Urgency:** "Act now before it's gone" pushes reaction over verification.

### Questions & Answers

* **Phishing tricks a person into acting rather than breaking into software. What is the general category of attack this makes it?**  
  `Social engineering`
* **The Wareville email pushes readers to act before the offer disappears. Which persuasion lever does that time pressure create?**  
  `Urgency`
* **The Google and Facebook fraud reached the staff who paid the invoices, never the security teams; phishing therefore targets ___ rather than machines?**  
  `People`

## Task 3: Reading the Red Flags

Before trusting any message, run through these five checks:

1. **Sender address:** A friendly display name can mask an unfamiliar address.
2. **Lookalike domains:** Watch for swapped characters, extra words, or missing letters.
3. **Masked links:** Preview the true URL before clicking.
4. **Urgency or pressure:** Sudden deadlines are a cue to slow down.
5. **Generic greetings:** Broad openers often point to mass campaigns.

Good spelling and personalization don't make an email safe. **Hover** on desktop (or press and hold on mobile) to inspect links, and confirm sketchy requests through a trusted **second channel**—not contact details inside the email.

**Mental rule:** Verify the sender → verify the destination → verify the request.

### Questions & Answers

* **On a desktop, which action lets you preview a link's true destination without clicking it?**  
  `Hover`
* **An email's display name reads TBFC HR, but the real address ends in `@wareville.thm` with a capital `I` where lowercase `l` belongs. What kind of deceptive domain is this?**  
  `Lookalike domain`
* **You get an unexpected, urgent request claiming to be from your employer. Before acting, you confirm it through a separate, known-good route. What is this route called?**  
  `Second channel`

## Task 4: The Verdict

Open **View Site** on the left and classify the messages in the Wareville inbox. Keep the check order tight—**source → destination → request**. If anything fails, don't click or download; report it and verify over a trusted second channel.

### Questions & Answers

* **What is the flag the Wareville inbox reveals once you clear the pass threshold?**
  <details>
  <summary>Click to reveal flag</summary>
    `THM{wareville_mcskidy_last_line_of_defense}`
  </details>

## Wrap-Up

That wraps up **Gone Phishing**—verify before you click or download anything, and see you on the next day of Advent of Cyber 2026.
