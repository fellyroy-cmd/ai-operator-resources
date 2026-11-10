# unslop: make your AI-built app stop looking AI-built

A free Claude Code skill by Damir Sokolovsky ([@heydamir](https://github.com/heydamir)), licensed CC BY 4.0.
Repo: https://github.com/heydamir/unslop

## Install (Mac / Linux)
```bash
git clone https://github.com/heydamir/unslop
mkdir -p ~/.claude/skills
cp -r unslop/skills/unslop ~/.claude/skills/
```

## Install (Windows, PowerShell)
```powershell
git clone https://github.com/heydamir/unslop
New-Item -ItemType Directory -Force $HOME\.claude\skills
Copy-Item -Recurse unslop\skills\unslop $HOME\.claude\skills\
```

Then start a **new** Claude Code session (skills load when a session starts).

## Use it
Open your project in Claude Code and type:
```
/unslop this dashboard
```
It audits the page first and proposes a direction before it edits anything. Say yes, and it redesigns.

Two prompts to try:
- `/unslop the landing page hero. Keep my brand colours.`
- `/unslop this settings screen. Less cards, clearer hierarchy.`

No project yet? The repo ships `examples/dashboard.html` and `examples/hero.html`, so you can try it on those first.

---
From Dara Obafemi · more free resources in The AI Operator Discord: https://discord.gg/ybqAFz6ATR
