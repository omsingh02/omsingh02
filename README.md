<div align="center">
  <img src="https://raw.githubusercontent.com/omsingh02/omsingh02/main/assets/banner.svg" alt="Om Singh. I build and ship open-source tools." width="100%" />
</div>

<p align="center">
  <a href="https://omsingh.me">omsingh.me</a> &nbsp;·&nbsp;
  <a href="https://omsingh.me/resume.pdf">Résumé (PDF)</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/omsingh02/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://omsingh.me/writings/">Writing</a> &nbsp;·&nbsp;
  <a href="mailto:contact@omsingh.me">contact@omsingh.me</a>
</p>

I’m a second-year computer science student at Galgotias University in Greater Noida. I’m looking for a remote internship in software or security engineering.

I build Android and desktop apps in Kotlin and Rust, and web apps with TypeScript and Postgres. I’m available part-time during the semester and full-time in summer 2027.

<br />

## Selected work

<table>
  <tr>
    <td width="42%" align="center" valign="middle">
      <a href="https://beckon.omsingh.me">
        <img src="https://github.com/omsingh02/beckon/raw/main/android/app/src/test/screenshots/remote-pad.png" width="150" alt="Beckon's touchpad screen" />
        <img src="https://github.com/omsingh02/beckon/raw/main/android/app/src/test/screenshots/remote-keys-dark.png" width="150" alt="Beckon's keyboard screen in dark mode" />
      </a>
    </td>
    <td valign="middle">
      <h3><a href="https://github.com/omsingh02/beckon">Beckon</a></h3>
      <b>Use an Android phone as a trackpad and keyboard.</b><br />
      On Wi-Fi, the Android app sends end-to-end encrypted input to a Rust companion on Windows, Linux or macOS. Over Bluetooth, it acts as a standard mouse and keyboard.<br /><br />
      <sub>Kotlin · Jetpack Compose · Rust · Noise protocol</sub><br /><br />
      <a href="https://beckon.omsingh.me">Get the app</a> &nbsp;·&nbsp; <a href="https://github.com/omsingh02/beckon">Source</a> &nbsp;·&nbsp; <a href="https://github.com/omsingh02/beckon/blob/main/crates/beckon-server/tests/e2e.rs">Pairing tests</a> &nbsp;·&nbsp; <a href="https://github.com/omsingh02/beckon/pull/29">Windows Enter fix</a> &nbsp;·&nbsp; <a href="https://omsingh.me/writings/beckon-enter/">Write-up</a>
    </td>
  </tr>
  <tr>
    <td width="42%" align="center" valign="middle">
      <a href="https://gatekeep.omsingh.me">
        <img src="https://github.com/omsingh02/gatekeep/raw/main/public/screenshots/delivery.png" width="320" alt="A Gatekeep delivery: its files, the people it was sent to, when each opened it and how many downloads they have left" />
      </a>
    </td>
    <td valign="middle">
      <h3><a href="https://github.com/omsingh02/gatekeep">Gatekeep</a></h3>
      <b>Send files to named recipients and track downloads.</b><br />
      Recipients sign in with an email code or password. I tested six requests for one remaining download with a fake database. One succeeded and five were refused. A separate test checks that a storage error leaves the download available for retry.<br /><br />
      <sub>Next.js · TypeScript · Supabase · Docker</sub><br /><br />
      <a href="https://gatekeep.omsingh.me">Site</a> &nbsp;·&nbsp; <a href="https://github.com/omsingh02/gatekeep">Source</a> &nbsp;·&nbsp; <a href="https://github.com/omsingh02/gatekeep/blob/main/tests/downloads.test.ts">Download tests</a> &nbsp;·&nbsp; <a href="https://omsingh.me/writings/gatekeep-last-download/">Why the counter alone isn’t enough</a>
    </td>
  </tr>
  <tr>
    <td width="42%" align="center" valign="middle">
      <a href="https://leery.omsingh.me">
        <img src="https://omsingh.me/work/leery/mobile-table-780.webp" width="150" alt="Leery's table on a phone" />
        <img src="https://omsingh.me/work/leery/mobile-bluff-780.webp" width="150" alt="A bluff being caught in Leery" />
      </a>
    </td>
    <td valign="middle">
      <h3><a href="https://github.com/omsingh02/leery">Leery</a></h3>
      <b>Bluff your way through a card game with friends or bots.</b><br />
      Two to eight players can join from a browser. Postgres checks every move and locks the room while applying it, so simultaneous plays resolve one at a time.<br /><br />
      <sub>TypeScript · React · Postgres · Supabase Realtime</sub><br /><br />
      <a href="https://leery.omsingh.me">Play it</a> &nbsp;·&nbsp; <a href="https://github.com/omsingh02/leery">Source</a> &nbsp;·&nbsp; <a href="https://github.com/omsingh02/leery/blob/main/supabase/migrations/20261007000000_engine.sql">Game rules</a>
    </td>
  </tr>
</table>

<br />

## More projects

| Project | What it does |
|:--|:--|
| **[gulms](https://github.com/omsingh02/gulms)** | Your university LMS from the terminal. Syncs courses, finds lectures, and turns slide decks into Markdown and PDF study notes. Rust. |
| **[hark](https://github.com/omsingh02/hark)** | Always-on song recognition for Linux, published as an MPRIS2 player for Waybar, GNOME, KDE and playerctl. Rust. |
| **[hivectl](https://github.com/omsingh02/hivectl)** | Per-key RGB, live animations and a music visualizer for the Kreo Hive 98 on Linux, straight over hidraw. Python. [Demo](https://hivectl.vercel.app). |
| **[Reel](https://reel.omsingh.me)** | A private-first movie and TV watchlist with episode progress, stats and an MCP server. React, Supabase. |
| **[Bunny Runner](https://bunny.omsingh.me)** | A 3D endless runner for the browser. About 34 KB gzipped of its own code. Three.js. |
| **[tempmail-watcher](https://github.com/omsingh02/tempmail-watcher)** | A CLI that waits for a verification email and copies the code or link to your clipboard. |

<br />

<p align="center">
  <sub>Greater Noida, India &nbsp;·&nbsp; <a href="https://omsingh.me">omsingh.me</a></sub>
</p>
