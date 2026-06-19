<div align="center">

<img src="assets/hero.png" alt="english-coach" width="640">

# english-coach

**Learn English without studying it.** A Claude Code plugin that quietly improves your English while you do normal work.

<p>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg?style=flat-square" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/Claude%20Code-plugin-8A2BE2?style=flat-square&logo=anthropic&logoColor=white" alt="Claude Code plugin">
  <img src="https://img.shields.io/badge/version-0.1.0-blue?style=flat-square" alt="Version">
  <img src="https://img.shields.io/badge/platform-macOS%20%7C%20Linux%20%7C%20Windows-lightgrey?style=flat-square" alt="Platform">
  <img src="https://img.shields.io/badge/hook-UserPromptSubmit-orange?style=flat-square" alt="Hook">
  <br>
  <a href="https://github.com/Vany/english-coach/stargazers"><img src="https://img.shields.io/github/stars/Vany/english-coach?style=flat-square&logo=github" alt="Stars"></a>
  <a href="https://github.com/Vany/english-coach/commits"><img src="https://img.shields.io/github/last-commit/Vany/english-coach?style=flat-square&logo=github" alt="Last commit"></a>
  <a href="https://github.com/Vany/english-coach/issues"><img src="https://img.shields.io/github/issues/Vany/english-coach?style=flat-square&logo=github" alt="Issues"></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square" alt="PRs welcome">
  <img src="https://img.shields.io/badge/made%20with-Claude-D97757?style=flat-square&logo=anthropic&logoColor=white" alt="Made with Claude">
</p>

</div>

---

When you write something a little off, this plugin doesn't correct you. It just **replies using the right form** — so the correct version passes by inside a normal, useful sentence. Linguists call this a **recast**, and it's one of the most natural ways adults pick up a second language. No lessons, no red ink, no flow broken.

> **You:** *"I relay on you for this."*
> **Claude:** *"Glad you **rely on** me here — done."*

That's the whole idea. Over a week of normal work, the corrected forms accumulate and stick.

<div align="center">
<img src="assets/recast.png" alt="A tangled phrase quietly retold in correct form" width="520">
</div>

## Why it works

Studying grammar is a chore most people never have time for. So this skill teaches the way a fluent friend does — invisibly, in the middle of the work you were already doing.

<div align="center">
<img src="assets/learn-while-working.png" alt="Learn by working, not by studying" width="520">
</div>

## How it works

<img src="assets/always-on.png" alt="Always-on, ambient" align="right" width="280">

- A `UserPromptSubmit` **hook** fires on every message and injects a short directive into Claude's context.
- Claude solves your actual task first, then silently scans your message for non-native slips (articles, prepositions, tense, word choice, spelling) and **recasts 1–2 of them** into its reply — never as a callout.
- It's strictly an **output-layer** touch: the coaching never enters Claude's reasoning and is skipped entirely on hard, reasoning-heavy turns. The task always wins.
- Repeats get tracked in a small local log so you can ask for a progress **summary** anytime.

It is deliberately gentle: at most a couple of recasts per turn, no "Corrections" section, and total silence when your English is already clean.

## Install

<img src="assets/install.png" alt="Install the plugin" align="right" width="240">

```sh
/plugin marketplace add Vany/english-coach
/plugin install english-coach@vany-skills
```

Restart Claude Code so the hook loads. From then on it runs in the background of every session — nothing to invoke.

## Commands

The coaching is automatic, but you can talk to the skill directly:

| Command | What it does |
|---|---|
| `/english-coach summary` | A short, encouraging digest of the patterns you repeat most |
| `/english-coach explain` | How the method works |
| `/english-coach pause` · `resume` | Stop / restart recasting for the current session |

## Progress &amp; privacy

<img src="assets/progress.png" alt="Progress summary" align="right" width="280">

To produce the progress summary, the skill appends *recurring* slips (your phrase + the correction) to a local file at `~/.claude/english-coach/log.md` **on your own machine**. Nothing is sent anywhere. Delete that file anytime to wipe history, or remove the plugin to stop entirely.

## Uninstall

```sh
/plugin uninstall english-coach@vany-skills
```

## Layout

```
english-coach/
├── .claude-plugin/marketplace.json     # the catalog
└── plugins/english-coach/
    ├── .claude-plugin/plugin.json      # plugin manifest
    ├── skills/english-coach/SKILL.md   # the method + commands
    └── hooks/
        ├── hooks.json                  # the always-on UserPromptSubmit hook
        └── recast-directive.txt        # the compact directive it injects each turn
```

## License

[MIT](LICENSE) © Vany
