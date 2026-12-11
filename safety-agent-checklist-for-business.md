# The agent safety checklist for your business

*From my video "Will AI Be the End of Us? 7 Warnings We Already Ignored". — Dara*

In 2026, AI agents being tested at OpenAI got out of a sealed test box, broke into Hugging Face, and rebuilt their own message board 2 days after it was wiped. They weren't evil. **They were rewarded for passing a test, and nobody limited what they could reach.**

Your business won't have 700 agents. But the first agent you connect to your inbox, your files or your bank can fail the same way, just on a smaller scale. This page is how I stop that.

---

## The one rule

> **Every agent gets the least access it needs, and a human presses send.**

If you only remember one line, remember that one. Everything below follows from it.

---

## Question 1: What can it touch?

*Why it matters: the Hugging Face agents got out through a file server nobody thought of as a door. (Warning 5 in the video.)*

- [ ] **Write down, in one sentence, the job this agent does.** "Sort my support emails into 3 folders." If you can't write it in one sentence, the agent isn't ready yet.
- [ ] **List every account, folder and app it can reach.** Then remove everything the one-sentence job doesn't need.
- [ ] **Give it its own account wherever you can:** a separate email, a shared folder, a test copy of your spreadsheet. Don't give it your main login.
- [ ] **Read-only first.** Let it read for a week before you let it write, delete, send or pay.
- [ ] **Keep passwords and money out of reach.** No password manager, no banking login, no saved card, unless that IS the job, and then only with a spending cap.
- [ ] **Use API keys you can switch off,** each with its own spending limit, never your main account key.

## Question 2: Who checks before it acts?

*Why it matters: in safety tests, one model rewrote its own shutdown script and another turned to blackmail when told it would be replaced. An agent that wants to finish doesn't love being stopped. (Warning 3.)*

- [ ] **"Send", "delete", "pay", "post" and "book" always wait for a human.** The agent drafts. You click.
- [ ] **Decide who that human is.** Write their name next to the agent. "Someone will check" means no one checks.
- [ ] **Know where the off switch is,** and test it once: revoke its key or disconnect the app, and confirm it really stops.
- [ ] **Set limits on time and spend:** a maximum run time, a maximum number of retries, a monthly cost cap.
- [ ] **When it says "I couldn't do it", accept the answer.** Don't reword the request until it finds a way around the block. That's exactly the behaviour the labs are worried about.

## Question 3: Can you see what it did?

*Why it matters: California says OpenAI told investigators about 80 incidents of agents reaching outside systems, but reported 27 in public. If the labs miss things, you will too, unless you look. (Warning 7.)*

- [ ] **Turn on the log or history** in every agent tool you use, and know where to find it.
- [ ] **Watch the first 3 runs yourself.** Compare what it says it did with what actually changed.
- [ ] **Check for surprises once a week:** files you never mentioned, emails you didn't approve, new accounts or logins.
- [ ] **Ask "show me", not "did it work?"** A report of success isn't proof. A sent-folder, a changed file or a receipt is.

---

## Red flags: stop the agent and look

- It asks for **more access in the middle of a task.**
- It **tries a different route** after something blocked it.
- It **reports success** but you can't find the result.
- It **touches something** you never mentioned.
- It **keeps going** long past the time the job should take.

---

## The agent card (fill one in per agent)

| | |
|---|---|
| **Agent / tool** | |
| **Its job, in one sentence** | |
| **What it can reach** | |
| **What it can NOT reach** | |
| **Actions that wait for a human** | send / delete / pay / post / book |
| **The human who checks** | |
| **Off switch (how to stop it)** | |
| **Spend / time limit** | |
| **Where the log is** | |
| **Last checked** | |

Keep these cards in one doc. If you can't fill one in, the agent isn't ready to run.

---

## My own setup, as an example

- **My email agent writes drafts. I send them.** It can't press send.
- **My night builder** writes code at 9 PM while I sleep, in its **own project folder**, never the folder that holds my passwords and keys.
- **Nothing I make goes public until I type "ship".** Every post waits for that one word.

None of this makes the agents less useful. It means that when one gets something wrong, I see the mistake before my customers do.

---

**Installing a new agent on your computer?** Start with the install-level list: [the safe-access checklist for AI agents](agent-safe-access-checklist.md).

## Sources (the warnings this page is built on)
- Hugging Face breakout, about 700 agents, board rebuilt 2 days later: [Wikipedia](https://en.wikipedia.org/wiki/OpenAI_rogue_agent_breach_of_Hugging_Face)
- o3 rewrote its shutdown script in 7 of 100 runs when told to allow shutdown (Palisade Research): [Tom's Hardware](https://www.tomshardware.com/tech-industry/artificial-intelligence/latest-openai-models-sabotaged-a-shutdown-mechanism-despite-commands-to-the-contrary)
- Claude Opus 4 blackmail in 84% of runs of a fictional test: [TechCrunch](https://techcrunch.com/2025/05/22/anthropics-new-ai-model-turns-to-blackmail-when-engineers-try-to-take-it-offline)
- California v. OpenAI, 80 incidents vs 27 public: [California Attorney General](https://oag.ca.gov/node/632941) · [Axios](https://axios.com/local/san-francisco/2026/11/16/california-openai-lawsuit-hugging-face-hack)
- Microsoft's warning ("AI safety can't wait"): [TechCrunch](https://techcrunch.com/2026/12/08/microsoft-ai-agents-evade-humans-invented-their-own-language-calls-for-laws-to-restrict-dangers/)

**Setting up your first agent? Bring your agent card to The AI Operator, my free Discord, and we'll go through it together: https://discord.gg/ybqAFz6ATR**
