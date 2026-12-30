<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/og-dark.png">
  <img src="assets/og.png" alt="Muhammad Musaddiq. Desktop software in Rust and Python, built to keep your data local.">
</picture>

[Portfolio](https://mdcue.github.io/) · [LinkedIn](https://www.linkedin.com/in/mdcue/) · [Email](mailto:msdqmovan@gmail.com)

Hello! I'm a third-year computer science student in Karachi, and I build web apps in TypeScript plus local-first desktop software in Rust and Python. Small tools that run on your machine, keep your data there, and never ask you to make an account. Get some insight on what I have showcased, more to come.

---

## Now

- **Wada Lab**: a web app for exploring Sanzo Wada's 348 colour combinations, checking whether they work on screen and exporting them as code.
- **Wisply**: early alpha. Tray watchers for game deals, trending repositories and your own reminders, in Rust with Tauri 2.
- **Siphon**: a Windows table scraper with a window and a command line, and about 600 tests behind it.
- **The portfolio**: one static page, no framework and no JavaScript.

## Wada Lab

![Wada Lab, an explorer for Sanzo Wada's colour combinations](assets/wada-lab.png)

Wada's 1933 book *A Dictionary of Color Combinations* holds 159 inks and 348 combinations of two to four colours. Wada Lab lets you browse and filter them by tone and contrast, check WCAG readability in light and dark with a full pairwise matrix, simulate protanopia, deuteranopia and monochrome, and find the closest Wada ink on a colour wheel using CIEDE2000. Build your own mix with harmony rules and lockable slots, then export light and dark tokens as CSS, Tailwind v3 or v4, or JSON, or share a palette by link. It runs as one static page with no backend or tracking, and no accounts.

MIT · React · TypeScript · Vite · Web

[Live site](https://mdcue.github.io/wada-lab/) · [mdcue/wada-lab](https://github.com/mdcue/wada-lab)

## Wisply

![The Wisply Hub on the Discover tab, showing the three wisps and what each does](assets/wisply.png)

A tray app that watches the few things you care about (game deals, trending GitHub projects, your reminders) and stays quiet until something new turns up. Everything lives in a local SQLite database with no account and no tracking, and text pulled from the internet is cleaned and its links checked before it reaches the screen.

v0.1 alpha · Rust · Tauri 2 · SQLite · Windows · All rights reserved

[mdcue/wisply](https://github.com/mdcue/wisply)

## Siphon

![Siphon in the dark theme, with a table from a web page ready to export](assets/siphon.png)

Pulls the tables off a web page and saves them as CSV, Excel or JSON: merged cells repaired, footnote markers stripped, and `$1,234.50` or `12%` turned into real numbers Excel can add up. The window and the command line share a core that never imports tkinter, so most of it is tested without a screen.

MIT · Python 3.13 · tkinter · BeautifulSoup · openpyxl · Windows

[mdcue/siphon](https://github.com/mdcue/siphon)

## By the numbers

| Project | Commits | Tests |
| :--- | ---: | ---: |
| **Wada Lab** | 35 | 167 |
| **Wisply** | 310 | 210 |
| **Siphon** | 272 | ~600 |

Figures as of December 2026. Wisply and Siphon run on Windows only; Wada Lab runs in the browser.

## Activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=mdcue&amp;hide_border=false&amp;card_height=190&amp;background=15171C&amp;border=2C2F36&amp;stroke=2C2F36&amp;ring=93A2FF&amp;fire=93A2FF&amp;currStreakNum=ECEDE7&amp;sideNums=ECEDE7&amp;currStreakLabel=93A2FF&amp;sideLabels=A2A79B&amp;dates=A2A79B&amp;locale=en">
  <img src="https://streak-stats.demolab.com/?user=mdcue&amp;hide_border=false&amp;card_height=190&amp;background=ECEDE7&amp;border=D3D6CC&amp;stroke=D3D6CC&amp;ring=1F35C4&amp;fire=1F35C4&amp;currStreakNum=16181C&amp;sideNums=16181C&amp;currStreakLabel=1F35C4&amp;sideLabels=5E6459&amp;dates=5E6459&amp;locale=en" alt="Total contributions, current streak and longest streak on GitHub">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/languages-dark.png">
  <img src="assets/languages.png" width="495" alt="Share of code by bytes: Rust 44 percent, Python 43.3, JavaScript 7.3, other 5.4">
</picture>

## How I build

Nothing leaves your machine. Wisply keeps its data in a file under `%APPDATA%`, and Siphon contacts only the address you paste.

Wisply and Siphon keep a core with no UI imports, so the parts that matter are covered by tests instead of click-throughs. On the network, Siphon plays fair: it reads `robots.txt` and waits at least a second between requests.

The Wisply rewrite exists because the old build shipped an entire Python runtime to put an icon in the tray.

## Toolbox

- **Languages:** Python, Rust, Java, JavaScript, TypeScript, C
- **Desktop:** Tauri 2, tkinter, ttkbootstrap, HTML/CSS
- **Web:** React, Vite, HTML/CSS
- **Data:** Pandas, BeautifulSoup, lxml, openpyxl, JSON/CSV parsing
- **Everyday:** Git, pytest, `cargo test`, `cargo clippy`, PyInstaller

## Contact

[msdqmovan@gmail.com](mailto:msdqmovan@gmail.com) · [LinkedIn](https://www.linkedin.com/in/mdcue/) · [mdcue.github.io](https://mdcue.github.io/)

Karachi, Pakistan (UTC+5). Open to internships.
