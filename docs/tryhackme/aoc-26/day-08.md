# AOC 2026 — Home (Page) Alone

**Home (Page) Alone** is a practical walkthrough of how the web actually works—from frontend building blocks to HTTP requests—while introducing new Advent of Cyber characters along the way.

## Task 1: Introduction

Jumping straight past the intro into Task 2 so we can get hands-on with the browser and the site.

![Home (Page) Alone room overview](https://raw.githubusercontent.com/swayan-basu/root-journal/main/docs/assets/images/day-08/aoc-home-page_alone01.png)

## Task 2: How a Web Page Is Made

Practically inspecting `https://tbfc-holiday-2026.thm/confirm` breaks down into three core layers:

* **HTML (HyperText Markup Language):** Defines the structure of a page using tags like `<h1>`, `<p>`, and `<img>`.
* **CSS (Cascading Style Sheets):** Controls visual styling—colors, typography, layout, sizing, and backgrounds (for example, `h1 { color: red; }` or styles inside `<style>`).
* **JavaScript:** Powers dynamic behavior, animations, pop-ups, and interactivity. Basic phishing pages can get by without it, while apps like TryHackMe rely on it heavily.

### Questions & Answers

* **What language defines the structure of web pages and uses tags like `<p>`?**  
  `HTML`
* **In the demo site (View Site → The Code — What the developer sees), what is the hex value of the page's background (e.g., `#AB2CD5`)?**  
  `#fdf6e3`
* **What language can be used for web page animation and interactivity?**  
  `JavaScript`

## Task 3: GET Bandits and Their Site

Time to look at how the browser talks to the server behind the scenes:

* **GET:** Fetches a page when you open it in a browser.
* **POST:** Sends data, such as logging in, submitting a form, or posting a comment.
* **DELETE:** Removes a resource, like deleting a comment or user.

![Domain resolution and HTTP flow for tbfc-holiday-2026.thm](https://raw.githubusercontent.com/swayan-basu/root-journal/main/docs/assets/images/day-08/aoc-home-page_alone02.png)

### Questions & Answers

* **What is the IP address of the malicious `tbfc-holiday-2026.thm` domain?**  
  `10.10.87.42`[cite: 21]
* **What User-Agent header did the browser provide?**  
  `Mozilla/5.0`
* **And what status code did the web server return?**  
  `200`

## Wrap-Up

That wraps up **Home (Page) Alone**—knowing HTML/CSS/JS plus HTTP methods makes spotting sketchy pages way easier.
