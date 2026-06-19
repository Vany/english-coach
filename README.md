# english-coach

**Learn English without studying it.** A Claude Code plugin that quietly improves your English while you do normal work.

When you write something a little off, it doesn't correct you. It just *replies using the right form* — so the correct version passes by inside a normal, useful sentence. Linguists call this a **recast**, and it's one of the most natural ways adults pick up a second language. No lessons, no red ink, no flow broken.

> You: *"I relay on you for this."*
> Claude: *"Glad you **rely on** me here — done."*

That's the whole idea. Over a week of normal work, the corrected forms accumulate and stick.

![english-coach](assets/hero.png)

## How it works

- A `UserPromptSubmit` **hook** fires on every message and injects a short directive into Claude's context.
- Claude does your actual task first, then silently scans your message for non-native slips (articles, prepositions, tense, word choice, spelling) and **recasts 1–2 of them** into its reply — never as a callout.
- Repeats get tracked in a small log so you can ask for a progress **summary** anytime.

It is deliberately gentle: at most a couple of recasts per turn, no "Corrections" section, and total silence when your English is already clean.

## Install

```sh
/plugin marketplace add vany/english-coach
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

## Privacy

To produce the progress summary, the skill appends *recurring* slips (your phrase + the correction) to a local file at `~/.claude/english-coach/log.md` on your own machine. Nothing is sent anywhere. Delete that file anytime to wipe history, or remove the plugin to stop entirely.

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

MIT © Vany
