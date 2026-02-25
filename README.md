# multibrain

> Three AI agents debate your topic — so you get ideas none of them would generate alone.

A Claude Code plugin that runs a structured 3-round brainstorming session with **Claude + Codex + Gemini** debating in parallel. No API keys required — uses CLI authentication.

## How it works

| Round | What happens |
|-------|-------------|
| **Round 1** | All three agents generate 4-5 ideas independently (no peeking) |
| **Round 2** | Each agent reads all 15 ideas and critiques: strongest, weakest, hybrid |
| **Round 3** | Claude synthesizes a consensus table + top-3 ranked ideas |

Research from NeurIPS 2024 shows heterogeneous multi-model debate produces **+4–6% accuracy** and **−30% fewer factual errors** vs. a single model — because different providers have different training biases.

## Install

```
/plugin install github:Alex-Fintore/multibrain-plugin
```

## Usage

```
/multibrain How to grow a Twitch stream audience
/multibrain Ideas for a new side project
/multibrain   ← will ask for topic
```

## Prerequisites

- **Codex CLI**: `npm install -g @openai/codex` + `codex login`
- **Gemini CLI**: `npm install -g @google/gemini-cli` + authenticate

If one agent is unavailable, the session continues with two participants.

## Why three different providers?

Claude (Anthropic), Codex (OpenAI), and Gemini (Google) are trained on different data by different teams — so they genuinely think differently. That's the entire point: diverse reasoning catches what echo chambers miss.

## License

MIT
