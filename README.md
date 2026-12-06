<p align="center">
  <img src="docs/img/desk.jpg" alt="Daruma Otoshi by Mount Fuji: a ring has just been knocked out, the daruma still standing" width="100%">
</p>

<h1 align="center">Daruma Otoshi · 達磨落とし</h1>

<p align="center">
  <b>The Japanese block toy</b> · a 3D game in your browser<br>
  Swipe the mallet, knock the rings out one by one, keep the daruma standing.
</p>

<p align="center">
  <a href="https://daruma.4xs.dev"><img src="https://img.shields.io/badge/遊_Play_now-daruma.4xs.dev-c8102e?style=for-the-badge&labelColor=2a1d17" alt="Play now"></a>
  <a href="https://darumagame.4xs.dev"><img src="https://img.shields.io/badge/Website-darumagame.4xs.dev-2a1d17?style=for-the-badge" alt="Website"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/price-free-2ea44f" alt="Free">
  <img src="https://img.shields.io/badge/install-none-2ea44f" alt="No install">
  <img src="https://img.shields.io/badge/platform-phone_·_tablet_·_desktop-blue" alt="Phone, tablet, desktop">
  <img src="https://img.shields.io/badge/three.js-3D-000000?logo=threedotjs&logoColor=white" alt="three.js">
  <img src="https://img.shields.io/badge/Cloudflare_Workers-F38020?logo=cloudflare&logoColor=white" alt="Cloudflare Workers">
</p>

---

## The toy

Daruma otoshi (“dropping the daruma”) is a traditional Japanese toy. A round-faced daruma doll stands on a stack of
painted wooden rings. You strike the rings out one at a time with a small hammer, the *kozuchi*, until he sits on the
base. One clean, quick, level hit, and he drops straight down. Too slow and he tips. Too hard and two rings fly.

<p align="center">
  <img src="docs/img/play.jpg" alt="The game on a phone: the daruma on four coloured rings, the mallet beside the bottom one, the power meter below" width="280">
</p>

## How to play

1. **Pick a ring.** Touch the ring you want to hit. Any ring works, bottom or middle.
2. **Swipe sideways.** Fast and level. The mallet comes from the side you start on, and the speed of your swipe is the force of the hit.
3. **Watch the meter.** The red zone is a clean hit for this ring. It shrinks as the stack gets taller and when the daruma already leans.

| | Phone & tablet | Keyboard |
|---|---|---|
| Pick a ring | tap it | `↑` `↓` |
| Pick the side | where your swipe starts | `←` `→` |
| Strike | swipe across the ring | hold `Space`, release in the red |

## Three levels in a row

| | Stack | |
|---|---|---|
| **壱** | 4 rings | painted wood, learn the swing |
| **弐** | 5 rings | rougher wood, a slow hit drags the stack |
| **参** | 7 thin rings | a tall, wobbly tower |

Play in a Kyoto tea house, below Mount Fuji or on an Okinawa beach, morning, day, sunset or night.

## Scoring

| | |
|---|---|
| Clean hit, the daruma barely moves | **+3** |
| Ring out, the stack wobbles | **+1** |
| Level cleared | **+10** |
| The ring only slid | **−1** |
| Two pieces out at once | **−2** |
| The daruma falls | **game over** |

When the run ends, sign it with **three letters** for the world top 10. No account, no e-mail.

## How it's made

- One plain `index.html` with **three.js**. The strike is a small physics model of its own (ring speed, friction drag on
  the stack, drop time, swipe angle, current lean), so the same swipe always gives the same result. **cannon-es** moves
  the flying ring and the collapse.
- Mallet, wood and crash sounds are synthesized in the browser. Japanese lines with English subtitles.
- Light theme by default, with a Day / Night switch.
- Hosted on **Cloudflare**: static assets, a small **Worker** and a **D1** database for the world score.

## About this repository

This repo holds the public website for Daruma Otoshi (the `docs/` folder, served at
[darumagame.4xs.dev](https://darumagame.4xs.dev) and on [GitHub Pages](https://kotyzap.github.io/GAME-Daruma-Otoshi/)).
The game's source code is not published here. Found a bug or have an idea? [Open an issue](../../issues).

More from the same tea house: [Konpira Fune Fune](https://github.com/kotyzap/GAME-Konpira) ·
[Tōsenkyō](https://github.com/kotyzap/GAME-Tosenkyo) · [Tora Tora](https://github.com/kotyzap/GAME-Tora-Tora)

## Support

If the daruma made you smile (or swear), you can buy him a cup of tea:

<a href="https://ko-fi.com/pavelk"><img src="https://img.shields.io/badge/Ko--fi-Buy_him_a_tea-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Support on Ko-fi"></a>

---

<p align="center">
  © 2026 Pavel Kotyza &lt;kotyza@gmail.com&gt; · <a href="https://4xs.dev">4xs.dev</a> · All rights reserved
</p>
