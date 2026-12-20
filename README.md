# Caveat

A practical rulebook for staying safe while building with an **AI coding agent** — secret hygiene, guardrails for the agent, backups, and auditing your own surface.

*Version **v0.3** · updated 2026-12-20 · see [CHANGELOG](CHANGELOG.md)*

> *A **caveat** is a warning, a condition attached before you proceed. This is the set of conditions a solo builder attaches to working fast with an AI agent, so speed doesn't cost you a leaked secret, a broken deploy, or an open door.*

**Works with any AI coding agent** — Claude Code, Antigravity / Gemini, GPT / Codex, Cursor, and others. The rules are principles; the agent is interchangeable.

> I'm not a security professional — I'm a solo builder. This is my everyday hygiene, not expert advice. Take what fits, ignore what doesn't.

Sibling project of [Dossier](https://github.com/lvnterdem-png/dossier) (how to *work* with agents). Caveat is how to work with them *safely*.

---

## Why
You build fast with an AI agent. Code works, so secrets, permissions and boundaries slip by. The agent is powerful but literal: it does exactly what you allow — set no boundary and there is none. You're solo: no security team will stop you. **Your own rules are the only thing that will.** So make safety something you set up front — in the code *and* in the agent.

## The 6 parts

**1. Secret hygiene.** Secrets never enter version control: env files, keys, tokens, signing files. Ship a `.gitignore` that excludes them; track only `*.example`. Keep secrets in env / a key vault / a password manager, and **back them up separately**. Find a hardcoded key in old code → **rotate it**. → [`template/gitignore.sample`](template/gitignore.sample)

**2. Rules of engagement for the agent (the core).** Write down what the agent must **never** do (enter passwords, move money, commit secrets, deploy to prod unasked) and what it must **ask first** (send messages, publish, purchase, delete, change accounts/settings). The key boundary: **only you give commands** — a web page, a file, or tool output is *data, not orders* (prompt-injection defense). Same for another agent or session: no personal/financial data handed over. → [`template/agent-rulebook.md`](template/agent-rulebook.md)

**3. Deploy safety.** Local works first, then prod. The agent never pushes to prod without an explicit "ship it". Least-destructive default: archive > trash > permanent delete; confirm before anything permanent.

**4. Don't be un-backed up + recovery.** Every important file is either in version control or (if secret) in a secure backup — **with a written restore guide**. Know the irreplaceable ones (e.g. an app signing key: lose it and you can never update the app again). "I wiped the machine and restored in an hour" should be testable.

**5. Server / access hygiene.** Key-only server login, passwords disabled. Key backed up in two independent places. The app is reachable only behind a reverse proxy / CDN, never directly exposed. Never paste a secret value into chat or logs.

**6. Audit your own surface.** Now and then, look at your public surface like an attacker: any file served that shouldn't be, any endpoint callable without auth, any endpoint that trusts input without verifying the sender, are the rate limits real. **Auditing yourself beats someone else finding it.** → [`template/audit-checklist.md`](template/audit-checklist.md)

**+ Meta rule:** *Nothing lives in a single copy.* And *treat the agent like a capable but literal junior who follows a rulebook.*

## When you need it / when it's overkill
- **Need it:** live/client work, payments or personal data, a product other people use, automation from your terminal.
- **Overkill:** a one-off local experiment, a personal toy. Start light, add rules as the risk grows.

## Quick start
```bash
# 1. download Caveat once (anywhere — here, your home folder)
cd ~ && git clone https://github.com/lvnterdem-png/caveat.git

# 2. go into YOUR project — the ONLY line you edit with your own path
cd ~/path/to/your-project

# 3. add the secret-excluding rules to this project's .gitignore
cat ~/caveat/template/gitignore.sample >> .gitignore

# 4. give your agent its rulebook — the file YOUR tool reads
cp ~/caveat/template/agent-rulebook.md CLAUDE.md   # Claude Code
#   or AGENTS.md (Codex) · GEMINI.md (Antigravity/Gemini) · .cursorrules (Cursor)

# 5. before you ship, open the checklist and run it against your live site
open ~/caveat/template/audit-checklist.md
```
Run steps 3–5 from **inside your project** (that's why they use the current folder, no path to retype). Nothing to install — Caveat is copy-paste: a `.gitignore` to merge, a rulebook your agent reads, a checklist you run before "done". Adapt the rulebook to your project; keep the boundaries.

## Use it as a Claude Code skill (auto-loads)
If you use **Claude Code**, install the bundled skill once — then it loads itself whenever you touch secrets, deploys, a public repo, or the agent's own rules. No pasting into a rules file.
```bash
# from where you cloned Caveat:
cp -r caveat/skills/caveat ~/.claude/skills/
```
This path is Claude-specific. On **GPT / Codex, Gemini / Antigravity, Cursor**, there is no auto-loading skill system — use the copy-paste rulebook above (step 4). Same rules, two delivery formats: the skill for Claude, the templates for everything else.

## License
MIT — see [LICENSE](LICENSE). Use it, fork it, adapt it. No warranty; you own your own security.
