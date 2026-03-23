# web-dance

A browser-console live-coding tool for choreographing any webpage, inspired by the practice of **Joana Chicau**.

## Context

This script draws directly from Joana Chicau's concept of **ChoreoGraphic Coding** — a hybrid vocabulary that maps post-modern dance onto web technologies. In her performances, the browser is split into two stages:

> *"The computer screen is divided in two stages: the frontstage, the interface a user normally accesses, and the backstage — the web console — in which programming languages can be run."*
> — Joana Chicau

The **frontstage** is any rendered webpage. The **backstage** is the browser's developer console. Code typed live in the console becomes a choreographic score: HTML elements move, transform, and dissolve in real time, turning a Wikipedia article, a news site, or a museum page into a performance space.

`web-dance.js` is a small instrument for that practice. Paste it into the console of any page and use the keyboard to layer motion onto whatever is already there.

---

## Usage

1. Open any webpage in your browser.
2. Open the developer console: `F12` or `Cmd+Opt+I` → **Console** tab.
3. Paste the contents of `web-dance.js` and press Enter.
4. Use the keyboard shortcuts printed to the console to perform.

```
🎹 Choreography
  1  [■ OFF]  img rotate
  2  [■ OFF]  text dance
  3  [■ OFF]  font chaos
  4  [■ OFF]  img wobble
  9  [SYNC  ]  img rotation mode
  8  [SYNC  ]  img wobble mode
  0  [RESET]   kill all
```

---

## Controls

| Key | Effect | Notes |
|-----|--------|-------|
| `1` | Toggle image rotation | All images rotate in sync on a Y-axis |
| `2` | Toggle text choreography | Each text element gets a random movement pattern (float, shake, wobble, stretch, tilt, bounce) |
| `3` | Toggle font chaos | Font sizes randomise across the entire page every 100 ms |
| `4` | Toggle image wobble | All images wobble in unison |
| `9` | Switch rotation mode | Toggle between **sync** (all images together) and **random** (each image independently) |
| `8` | Switch wobble mode | Toggle between **sync** and **random** per-image wobble |
| `0` | Kill all | Stop every effect and reset to a clean state |

---

## About Joana Chicau

Joana Chicau ([joanachicau.com](https://joanachicau.com)) is a graphic designer, programmer, researcher, and dance artist whose work lives at the intersection of choreography, web technologies, and performance. Trained in classical ballet in Porto and media design at the Piet Zwart Institute in Rotterdam, she developed ChoreoGraphic Coding as a way to embody code as movement and movement as code.

Her performances have been presented at IRCAM, NMF, ISEA, TOPLAP, ICLC, and beyond.

### Further resources

- Portfolio and practice: [joanachicau.com](https://joanachicau.com)
- Research channel: [are.na/joana-chicau](https://www.are.na/joana-chicau)
- Anatomies of Intelligence: [anatomiesofintelligence.github.io](https://anatomiesofintelligence.github.io)
- Critical Code Recipes (includes Web Choreographies): [criticalcode.recipes](https://criticalcode.recipes)
- Talk — *A WebPage in Three Acts*, CCC 2018: [media.ccc.de/v/35c3-9598](https://media.ccc.de/v/35c3-9598)
- TOPLAP feature on ChoreoGraphic Coding: [blog.toplap.org](https://blog.toplap.org)
