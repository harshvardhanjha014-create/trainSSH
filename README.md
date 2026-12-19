# HTB//SIM — Offline Cyber Trainer

A zero-dependency, browser-based cybersecurity & Linux CLI trainer designed for 100% offline practice. Built with a clinical, *Mr. Robot*-inspired analyst console aesthetic, it simulates real-world enumeration, log triage, and decoding workflows without requiring a VM, Docker setup, or live network.

<img width="1280" height="709" alt="image" src="https://github.com/user-attachments/assets/3c30ae9a-73ce-4483-83e7-178694e87565" />


## Features

- **Simulated Linux Terminal:** Practice common recon and triage commands (`ls -la`, `find`, `cat`, `grep`, `ps aux`, `ss -tulnp`, `env`, encoding/decoding tools) against realistic mock filesystems.
- **CTF-Style Missions:** Multi-category challenges spanning Recon, Log Analysis, Web/Source Review, Crypto/Encoding, DFIR, and PrivEsc—complete with progressive hints and offline flag validation.
- **ARENA Mode:** Guided Linux investigation walkthroughs to build command-line muscle memory.
- **Work Mode (`Eba$` Economy):** 10 storyline-based incident contracts that reward in-game **`Eba$`** currency upon completion, tracked in a persistent dashboard bar and ledger.
- **Open World (`open-world.html`):** An inbox-style threat triage workspace with advisory feeds (with built-in offline fallback), defensive remediation checklists, and an embedded terminal.
- **Built-in Workbench:** Tabbed `Terminal`, `Scratchpad`, and `Cheat Sheet` saved automatically via `localStorage`.

## Quick Start

### Run Locally (Offline)
1. Clone or download this repository.
2. Open `index.html` directly in any modern browser.
   - No build step, backend, or internet connection required (`file://` works out of the box).

### Play Live (GitHub Pages)
Once you enable GitHub Pages in **Settings → Pages → Deploy from branch (`main` / root)**, link your live URL here:
`https://<your-username>.github.io/<repo-name>/`

## Project Structure

```text
├── index.html        # Main trainer (Terminal, Missions, ARENA, Work mode, Eba$)
├── open-world.html   # Standalone inbox-style threat triage workspace
├── README.md
└── LICENSE
```

## How It Was Built

This project was built through **AI-assisted prototyping** (using Gemini and Antigravity) and iteratively designed, tested, and debugged hands-on as a personal learning tool for Linux CLI navigation and cybersecurity fundamentals.

## Disclaimer

This is an **educational sandbox**. All filesystems, IP addresses, logs, vulnerabilities, and flags are completely simulated. It does not perform live scanning, contain real exploit payloads, or interact with external targets.

## License

[MIT](LICENSE)
