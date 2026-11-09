# The Claude Code leak checklist

*From my "Claude Code just leaked passwords in 1,122 public GitHub repos" short. — Dara*

**What happened:** when you pick "Yes, and don't ask again", Claude Code saves that command to `.claude/settings.local.json` in your project. If the command had a password typed into it, the password gets saved too. Apiiro scanned 104,185 public copies of that file on GitHub and flagged 1,122 with real-looking secrets: 1,379 credentials, including 379 database passwords, 43 SSH logins and 23 AWS keys. (They didn't try the credentials, but one company confirmed its key was live.)

**Am I safe by default?** Partly. When Claude Code creates the file it adds it to your computer's global git ignore list. That does NOT protect you if the folder became a git repo later, you cloned the project on another machine, the file was made by hand, or it was already committed.

Run these from your project folder. Takes about 2 minutes.

## 1. Was the file ever committed?

```bash
git log --all --oneline -- .claude/settings.local.json
```

- [ ] **No output?** Never committed in this repo. Skip to step 5.
- [ ] **Got commits?** Keep going, even if the file is gone now. Old versions stay in history.
- [ ] **Check GitHub too.** Logged in, search `user:YOUR-USERNAME path:.claude/settings.local.json`. Search can miss things, so the command above is the one to trust.

## 2. What's inside it?

```bash
git log -p --all -- .claude/settings.local.json
```

- [ ] **Read the `allow` lines,** old versions included. Look for `PGPASSWORD=`, `sshpass -p`, `mysql -p`, `postgres://user:password@`, and anything shaped like a key (`ghp_`, `AKIA`, `sk-`).
- [ ] **Don't rely on a scanner alone.** Of the 1,122 files, gitleaks caught 564 and TruffleHog 643. 215 got past both, because an inline password looks like an ordinary word.

## 3. Found a secret? Rotate it first

- [ ] **Change every password, key and token you found.** Do this before any cleanup. Deleting the file doesn't remove it from history, forks or clones, so treat anything that was public as burned.
- [ ] **Check that provider's logs** for logins or usage you don't recognise.

## 4. Stop tracking the file

```bash
git rm --cached .claude/settings.local.json
```

- [ ] **Add this line to your project's `.gitignore`:** `.claude/settings.local.json`
- [ ] **Commit and push.** `--cached` keeps your local copy, so your settings still work.
- [ ] **Delete the secret lines from your local file.**
- [ ] **Optional: scrub history.** On a fresh clone, run `git filter-repo --invert-paths --path .claude/settings.local.json`, re-add your remote (the tool removes it), then force-push. This tidies up. It doesn't replace step 3.

## 5. Make sure it can't happen again

- [ ] **Never type a secret into a command.** Use a variable like `$DB_URL` so only the variable name gets saved.
- [ ] **See a real password in the command? Pick "Yes", not "don't ask again".**
- [ ] **Approve patterns, not exact commands,** like `Bash(npm run test *)`.
- [ ] **Turn on secret scanning** on your git host.
- [ ] **Add the ignore line to every project,** so it covers other machines and fresh clones.

**Rule of thumb:** anything you approve forever gets written down forever. Don't let a password be part of it.

---

Sources: [Apiiro's research](https://apiiro.com/blog/coding-agents-leaking-secrets-github-dont-ask-again) · [iTnews coverage, including Anthropic's response](https://www.itnews.com.au/news/dont-ask-again-in-anthropics-claude-code-leaks-developer-secrets-630203) · [Claude Code settings docs](https://code.claude.com/docs/en/settings)

**Talk agents and security with other builders in The AI Operator, my free Discord: https://discord.gg/ybqAFz6ATR**
