<div align="center">
  <h1>Arcade Relay (`Team-Arceus`)</h1>
  <p><strong>A fast, zero-dependency HTML5 Canvas mini-game hub with 5 arcade games, synthesized sound effects, and a 4-friend viral relay challenge flow for jammie.ai.</strong></p>

  <p>
    <a href="https://github.com/priyanshusingh9247/Team-Arceus/actions/workflows/ci.yml"><img src="https://github.com/priyanshusingh9247/Team-Arceus/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" /></a>
    <img src="https://img.shields.io/badge/HTML5-Canvas-E34F26?logo=html5&logoColor=white" alt="HTML5 Canvas" />
    <img src="https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=000" alt="Vanilla JavaScript" />
  </p>

  <p>
    <a href="#games">Games</a> •
    <a href="#features">Features</a> •
    <a href="#quick-start">Quick Start</a> •
    <a href="#project-structure">Structure</a>
  </p>
</div>

---

## Games

Switch between **5 playable arcade games** right from the top tab bar:

1. **Jam Drop** (`jam`) — Catch glowing Jam Notes, build combos, and dodge Static Glitches.
2. **Circuit** (`circuit`) — Fast reflex arcade mode.
3. **Blocks** (`blocks`) — Block-based arcade challenge.
4. **Ladder** (`ladder`) — Climbing timing challenge.
5. **Target** (`target`) — Precision target challenge.

## Features

- **30-Second Arcade Loop**: Score, combo multiplier (`x1+`), countdown timer, and 3-life hearts HUD.
- **4-Friend Viral Relay**: Generates shareable challenge links (`Copy Link`, `Share on WhatsApp`, native Web Share API), tracks hop progression (`Player 1` → `Player 4`), and previews the next hop.
- **Controls**: Mouse move, drag/touch on mobile, and keyboard (`←` / `→` or `A` / `D`).
- **Sound Toggle**: Built-in SFX toggle button with `aria-pressed` state.
- **Waitlist Modal**: Early-access waitlist flow linked to `jammie.ai`.
- **Zero Build Step**: Pure HTML, CSS, and vanilla JavaScript.

## Quick Start

```bash
git clone https://github.com/priyanshusingh9247/Team-Arceus.git
cd Team-Arceus

# Serve locally with any static server
python3 -m http.server 8080
```

Open `http://localhost:8080` in your browser.

## Project Structure

```text
Team-Arceus/
├── index.html   # Game canvas, HUD, relay & waitlist modal markup
├── styles.css   # Solid black, red, yellow, and green theme & responsive layout
├── game.js      # Canvas game engine & 5 mini-game modes
├── app.js       # Relay tracking, sharing, SFX toggle & waitlist UI handlers
└── .github/     # CI workflow, Dependabot & templates
```

## Community & License

- [CONTRIBUTING.md](CONTRIBUTING.md) • [SECURITY.md](SECURITY.md) • [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)
- Released under the [MIT License](LICENSE) — Copyright © 2027 Priyanshu Kumar Singh.
