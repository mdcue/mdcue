<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/og-dark.png">
  <img src="assets/og.png" alt="Muhammad Musaddiq. Fast, verifiable web and desktop software, built in TypeScript, Rust, and Python.">
</picture>

[Portfolio](https://mdcue.github.io/) · [LinkedIn](https://www.linkedin.com/in/mdcue/) · [Email](mailto:msdqmovan@gmail.com)

Hello! I'm a third-year computer science student in Karachi, and I build web apps in TypeScript plus local-first desktop software in Rust and Python. Small tools that run on your machine, keep your data there, and never ask you to make an account. Get some insight on what I have showcased, more to come.

---

## Now

- **Wada Lab**: a static web explorer for Sanzo Wada's 348 colour combinations, with WCAG checks, colour-vision previews and code exports.
- **Wisply**: early alpha. A local-first Windows tray hub for game deals, trending repositories and your own reminders, in Rust with Tauri 2.
- **Siphon**: a Windows table scraper with a window and a command line, backed by 625 tests.
- **The portfolio**: the Blueprint & Cobalt Specimen Index, one static page with no framework and no build step.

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
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=mdcue&amp;hide_border=false&amp;card_height=190&amp;background=15171C&amp;border=2C2F36&amp;stroke=2C2F36&amp;ring=93A2FF&amp;fire=93A2FF&amp;currStreakNum=ECEDE7&amp;sideNums=ECEDE7&amp;currStreakLabel=93A2FF&amp;sideLabels=A2A79B&amp;dates=A2A79B&amp;locale=en">
  <img src="https://streak-stats.demolab.com/?user=mdcue&amp;hide_border=false&amp;card_height=190&amp;background=F4F6F9&amp;border=BCC7D8&amp;stroke=BCC7D8&amp;ring=1D4ED8&amp;fire=1D4ED8&amp;currStreakNum=101D2E&amp;sideNums=101D2E&amp;currStreakLabel=1D4ED8&amp;sideLabels=3A4B61&amp;dates=3A4B61&amp;locale=en" alt="Total contributions, current streak and longest streak on GitHub">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/languages-dark.png">
  <img src="assets/languages.png" width="495" alt="Share of code by bytes: Rust 44 percent, Python 43.3, JavaScript 7.3, other 5.4">
</picture>

## How I build

Nothing leaves your machine. Wisply keeps its data in a file under `%APPDATA%`, and Siphon contacts only the address you paste.

Wisply and Siphon keep a core with no UI imports, so the parts that matter are covered by tests instead of click-throughs. On the network, Siphon plays fair: it reads `robots.txt` and waits at least a second between requests.

The Wisply rewrite exists because the old build shipped an entire Python runtime to put an icon in the tray.

## Technical Ledger

- **Languages:** Python, TypeScript, JavaScript, Rust, SQL, Java, C, HTML/CSS
- **Frameworks:** React, Vite, Tailwind CSS, Tauri 2, Tkinter, ttkbootstrap, SQLite
- **Data:** Pandas, BeautifulSoup, lxml, openpyxl, JSON/CSV parsing
- **Practices:** Automated testing, web accessibility, app security, CI/CD
- **Everyday:** Git, pytest, `cargo test`, `cargo clippy`, PyInstaller

## Education & Certifications

- **BS Computer Science (6th Semester)**, Virtual University of Pakistan · 2024 to present
- **CCNA: Introduction to Networks**, Cisco Networking Academy · Jan 2026
- **Data Analytics & Business Intelligence**, DigiSkills.pk · Mar 2026

## Contact

[msdqmovan@gmail.com](mailto:msdqmovan@gmail.com) · [LinkedIn](https://www.linkedin.com/in/mdcue/) · [mdcue.github.io](https://mdcue.github.io/)

Karachi, Pakistan (UTC+5). Open to SWE internships and full-time roles.
