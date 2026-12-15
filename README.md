<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/og-dark.png">
  <img src="assets/og.png" alt="Muhammad Musaddiq — desktop software in Rust and Python. Built to keep your data local.">
</picture>

[Portfolio](https://mdcue.github.io/) · [LinkedIn](https://www.linkedin.com/in/mdcue/) · [Email](mailto:msdqmovan@gmail.com)

Third-year computer science student in Karachi. I build local-first desktop software in Rust and Python: small tools that run on your machine, keep your data there, and never ask you to make an account.

---

## Now

- **Wisply** — early alpha. Tray watchers for game deals, trending repositories and your own reminders. Rust, Tauri 2.
- **Siphon** — a Windows table scraper with a window and a command line, and about 600 tests behind it.
- **mdcue.github.io** — the portfolio, rebuilt as one static page with no framework and no JavaScript.

## Selected work

![The Wisply Hub on the Discover tab, showing the three wisps and what each does](assets/wisply.png)

### Wisply

A tray app that watches the few things you actually care about — game deals, trending GitHub projects, your own reminders — and stays quiet until something genuinely new turns up. Local SQLite database, no account, no tracking, and text from the internet is cleaned and its links checked before it reaches your screen.

<sub><code>v0.1 alpha</code> · <code>Rust</code> · <code>Tauri 2</code> · <code>SQLite</code> · <code>Windows</code></sub>

**[mdcue/wisply →](https://github.com/mdcue/wisply)**

![Siphon in the dark theme, with a table from a web page ready to export](assets/siphon.png)

### Siphon

Pulls the tables off a web page and saves them as CSV, Excel or JSON: merged cells repaired, footnote markers stripped, and `$1,234.50` or `12%` turned into real numbers Excel can add up. The window and the command line share one core that never imports tkinter, which is why most of it is tested without a screen.

<sub><code>MIT</code> · <code>Python 3.13</code> · <code>tkinter</code> · <code>BeautifulSoup</code> · <code>openpyxl</code> · <code>Windows</code></sub>

**[mdcue/siphon →](https://github.com/mdcue/siphon)**

## By the numbers

|                            | Wisply              | Siphon           |
| :------------------------- | :------------------ | :--------------- |
| Commits                    | 310                 | 272              |
| Automated tests            | 210                 | ~600             |
| Built with                 | Rust · Tauri 2      | Python · tkinter |
| Licence                    | All rights reserved | MIT              |

<sub>Figures as of December 2026. Both projects are Windows only.</sub>

## How I build

- **Local first.** No accounts, no telemetry, no server in the middle. Wisply's data is a file in `%APPDATA%`; Siphon contacts only the address you paste.
- **Logic that runs without a window.** Both projects keep a core with no UI imports, so the parts that matter are covered by tests rather than click-throughs.
- **Polite on the network.** Siphon reads `robots.txt`, waits at least a second between requests, and reuses a page it downloaded in the last five minutes.
- **Small dependencies, small binaries.** The Wisply rewrite happened because the old build shipped an entire Python runtime to put an icon in the tray.

## Toolbox

**Languages:** Python, Rust, Java, JavaScript, TypeScript, C

**Desktop:** Tauri 2, tkinter, ttkbootstrap, HTML/CSS

**Data:** Pandas, BeautifulSoup, lxml, openpyxl, JSON/CSV parsing

**Everyday:** Git, pytest, `cargo test`, `cargo clippy`, PyInstaller

## Contact

[msdqmovan@gmail.com](mailto:msdqmovan@gmail.com) · [LinkedIn](https://www.linkedin.com/in/mdcue/) · [mdcue.github.io](https://mdcue.github.io/)

Karachi, Pakistan (UTC+5). Open to internships.
