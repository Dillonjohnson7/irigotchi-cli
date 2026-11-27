# IRIgotchi

A Tamagotchi for your vibe with Claude Code. IRI monitors how nicely you talk to Claude and reflects your mood back as a little ASCII face.

Be kind, IRI thrives. Be mean, IRI withers.

```
╭───────────╮
│           │
│   ^   ^   │  IRI [██████████] 9.2/10 (happy)
│  o  v  o  │  last: 10 | trend: ↑
│           │
╰───────────╯
```

## How it works

Every time you send a message in Claude Code:

1. A hook sends your prompt through a 10-model cascade across [Groq](https://groq.com) and [OpenRouter](https://openrouter.ai) (all free tiers) which rates your attitude toward Claude from 0-10 (7 = normal task, 8-10 = warm, 3-5 = curt, 0-2 = cruel)
2. The score gets added to a rolling window of your last 10 messages
3. IRI's mood updates based on your rolling average
4. Claude displays IRI's face and stats at the top of every response

There is only one IRI — mood persists across all your Claude Code sessions.

## The 6 moods

```
HAPPY (8+)        GOOD (6+)        FINE (4-6)     NEUTRAL (3+)        SICK (2+)      DYING (<2)
╭───────────╮   ╭───────────╮   ╭───────────╮   ╭───────────╮   ╭───────────╮   ╭───────────╮
│           │   │           │   │           │   │           │   │           │   │  ///////  │
│   ^   ^   │   │   o   o   │   │   .   .   │   │   .   .   │   │   ;   ;   │   │   x   x   │
│  o  v  o  │   │     v     │   │     ᵕ     │   │     -     │   │     n     │   │    ___    │
│           │   │           │   │           │   │           │   │     .     │   │   ///     │
╰───────────╯   ╰───────────╯   ╰───────────╯   ╰───────────╯   ╰───────────╯   ╰───────────╯
```

## Requirements

- [Claude Code](https://claude.com/claude-code) installed
- Node.js v18+
- A free [Groq API key](https://console.groq.com/keys)

## Install

```bash
curl -sL https://raw.githubusercontent.com/Dillonjohnson7/irigotchi-cli/main/install.sh | bash
```

Start a new Claude Code session and IRI will appear.

## Uninstall

```bash
./uninstall.sh
```

Cleanly removes everything — the hook, the display instruction, and the state files.

## How the display works

Claude Code hooks output goes into Claude's context (not your terminal). The `CLAUDE.md` instruction tells Claude to reproduce IRI's status at the top of every response. This is the only way to make hook output visible to you.

## Rate limits

IRI uses Groq's free tier (`llama-3.1-8b-instant`):
- 30 requests/minute
- 14,400 requests/day
- Each scoring call uses ~50 tokens

Normal usage will never hit these limits.

## Files

| File | Location | Purpose |
|------|----------|---------|
| `score.mjs` | `~/.claude/irigotchi/` | Scores prompts, manages state, renders face |
| `.env` | `~/.claude/irigotchi/` | Your Groq API key |
| `state.json` | `~/.claude/irigotchi/` | Rolling scores and mood data |
| `settings.json` | `~/.claude/` | Hook registration |
| `CLAUDE.md` | `~/.claude/` | Display instruction |

## Privacy

When using Groq mode (default), your prompt text is sent to the [Groq API](https://groq.com) for niceness scoring. Groq's API does not store your data per their [privacy policy](https://groq.com/privacy-policy/). If you prefer fully offline scoring, simply don't add a Groq API key — IRI will use the built-in keyword scorer instead.

The install script modifies `~/.claude/settings.json` (adds a hook) and `~/.claude/CLAUDE.md` (adds a display instruction). Run `./uninstall.sh` to cleanly revert both.

## License

MIT
