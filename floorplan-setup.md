# Floorplan: see how your AI-built app actually fits together

A free Claude Code plugin by [@haydenschmitty](https://github.com/haydenschmitty), MIT licence.
Repo: https://github.com/haydenschmitty/floorplan · No-install demo: https://haydenschmitty.github.io/floorplan-demo/

It draws an interactive, zoomable map of your codebase in plain English: every part, file and web request gets a name you can understand. It also runs a **Health** check (secret keys written into code, open database tables, webhooks anyone could fake, open endpoints) and shows **Recent work**: what the AI just changed.
It runs on the Claude plan you already have. No API keys.

## Before you start
- Claude Code installed and signed in
- Node 18 or newer (`node -v` to check)

## Install (same two commands on Mac and Windows)
Run these in your terminal (Mac: Terminal · Windows: PowerShell):
```bash
claude plugin marketplace add haydenschmitty/floorplan
claude plugin install floorplan@floorplan
```
Then start a **new** Claude Code session in your project folder (plugins load when a session starts).

Windows tip: if `claude` isn't found in PowerShell, close and reopen the window after installing Claude Code, or run it from the folder where you normally start Claude Code.

## Use it
In Claude Code, inside your project:
```
make me a floorplan of my app
```
Claude scans the project, writes the plain-English descriptions and opens the map.

## Prompts to ask it next
- `Give me the one-minute tour.`
- `What needs fixing?` (opens the Health findings)
- `What did we just change?` (Recent work)
- `Walk me through what happens when a user signs up.`
- `Which parts talk to outside services, and what do they send?`
- `Explain the main server like I've never coded.`

Start with the Health check. If it finds a secret key in your code, move it to an environment variable and rotate the key.

---
From Dara Obafemi · more free resources in The AI Operator Discord: https://discord.gg/ybqAFz6ATR
