<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/og-dark.png">
  <img src="assets/og.png" alt="Muhammad Musaddiq. Fast, verifiable web and desktop software, built in TypeScript, Rust, and Python.">
</picture>

[Portfolio](https://mdcue.github.io/) · [LinkedIn](https://www.linkedin.com/in/mdcue/) · [Email](mailto:msdqmovan@gmail.com)

Hello! I'm a third-year computer science student in Karachi, and I build web apps in TypeScript plus local-first desktop software in Rust and Python. Small tools that run on your machine, keep your data there, and never ask you to make an account. Three of my projects are below, with more to come.

---

## Now

Wisply is in early alpha, and my [portfolio](https://mdcue.github.io/) has a new Blueprint & Cobalt Specimen Index design.

## Specimen 01 — Wada Lab

![Wada Lab, an explorer for Sanzo Wada's colour combinations](assets/wada-lab.png)

Wada's 1933 book *A Dictionary of Color Combinations* holds 159 inks and 348 combinations of two to four colours. Wada Lab lets you browse and filter them by tone and contrast, check WCAG readability in light and dark with a pairwise matrix, simulate protanopia, deuteranopia and monochrome, and find the closest Wada ink on a colour wheel using CIEDE2000. Harmony rules and lockable slots handle custom mixes, with light and dark token export to CSS, Tailwind v3 or v4, and JSON, plus shareable palette links. It runs as one static page with no backend, tracking or accounts.

MIT · React · TypeScript · Vite · Tailwind CSS · Web

[Live site](https://mdcue.github.io/wada-lab/) · [mdcue/wada-lab](https://github.com/mdcue/wada-lab)

## Specimen 02 — Wisply

![The Wisply Hub on the Discover tab, showing the three wisps and what each does](assets/wisply.png)

A tray app that watches game deals, trending GitHub projects and your reminders, and stays quiet until something new turns up. Everything lives in a local SQLite database with no account or tracking, and text pulled from the internet is cleaned and its links checked before it reaches the screen.

v0.1 alpha · Rust · Tauri 2 · SQLite · Windows · All rights reserved

[mdcue/wisply](https://github.com/mdcue/wisply)

## Specimen 03 — Siphon

![Siphon in the dark theme, with a table from a web page ready to export](assets/siphon.png)

Pulls tables off a web page and saves them as CSV, Excel or JSON. Merged cells are repaired, footnote markers stripped, and values such as `$1,234.50` or `12%` become numbers Excel can add up. The window and command line share a core that never imports tkinter, so most of it is tested without a screen.

MIT · Python 3.13 · tkinter · BeautifulSoup · openpyxl · Windows

[mdcue/siphon](https://github.com/mdcue/siphon)

## By the numbers

Across the three projects, there are 1,000+ automated tests.

| Project | Impact | Commits | Tests |
| :--- | :--- | ---: | ---: |
| **Wada Lab** | 348 colour combinations · CI-gated GitHub Pages | 35 | 160+ unit & browser |
| **Wisply** | 533 MB → 3–4 MB installer (Rust + Tauri 2 rewrite) · HTTPS allowlist | 310 | 250+ |
| **Siphon** | UI-free core · MIT licensed | 272 | 625 |

Figures as of December 2026. Wisply and Siphon run on Windows only; Wada Lab runs in the browser.

## Activity

<picture>
