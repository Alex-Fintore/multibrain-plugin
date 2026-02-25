# Multi-Agent Brainstorming

Run a three-agent brainstorming session: Claude + Codex + Gemini using a 3-round debate protocol.

## Argument: $ARGUMENTS

If argument is empty — ask for a topic.

## Prerequisites

This skill requires:
- **Codex CLI** — `npm install -g @openai/codex` + `codex login`
- **Gemini CLI** — `npm install -g @google/gemini-cli` + authenticate via `gemini` (requires `GEMINI_API_KEY` or Google auth)

## Pre-flight Check

Before Round 1, run in Bash:

```bash
# Check agent availability
command -v codex >/dev/null 2>&1 || echo "ERROR: codex not found — install: npm i -g @openai/codex"
command -v gemini >/dev/null 2>&1 || echo "ERROR: gemini not found — install: npm i -g @google/gemini-cli"

# Cross-platform temp dir
TMPDIR="${TMPDIR:-/tmp}"
echo "Using TMPDIR: $TMPDIR"
```

If an agent is unavailable — notify the user and continue with two participants instead of three.

## Protocol

### Round 1 — Ideation (parallel)

1. **Claude (you)** generates 4-5 ideas on the topic independently — as text, before calling agents.

2. Launch **Codex and Gemini in parallel**:

```bash
TMPDIR="${TMPDIR:-/tmp}"
TOPIC="[TOPIC]"

codex exec --skip-git-repo-check --ephemeral --sandbox read-only \
  -o "$TMPDIR/codex_r1.txt" \
  "You are brainstorming ideas about: $TOPIC
Generate 4-5 distinct creative ideas. Output: numbered list only, one sentence per idea, no explanations." \
  2>"$TMPDIR/codex_r1_err.log" &

gemini -p "You are brainstorming ideas about: $TOPIC
Generate 4-5 distinct creative ideas. Output: numbered list only, one sentence per idea, no explanations." \
  > "$TMPDIR/gemini_r1.txt" 2>"$TMPDIR/gemini_r1_err.log" &

wait

# Validate output
[ -s "$TMPDIR/codex_r1.txt" ] || echo "WARNING: Codex R1 empty — check $TMPDIR/codex_r1_err.log"
[ -s "$TMPDIR/gemini_r1.txt" ] || echo "WARNING: Gemini R1 empty — check $TMPDIR/gemini_r1_err.log"

cat "$TMPDIR/codex_r1.txt"
cat "$TMPDIR/gemini_r1.txt"
```

Show all three idea sets. If a file is empty — skip that agent in subsequent rounds.

### Round 2 — Cross-Critique (parallel)

Give **your own critique** (strongest idea from all ideas, weakest, hybrid) before calling agents.

Then launch Codex and Gemini in parallel:

```bash
TMPDIR="${TMPDIR:-/tmp}"

CRITIQUE_PROMPT="You are critiquing brainstorming ideas about: [TOPIC]

## Claude's ideas:
[CLAUDE IDEAS]

## Codex's ideas:
[CODEX IDEAS]

## Gemini's ideas:
[GEMINI IDEAS]

Tasks:
1. Strongest: best idea from all ideas + why in one sentence.
2. Weakest: worst idea + flaw in one sentence.
3. Hybrid: one new idea combining the best elements.

Format strictly:
Strongest: [idea + reason]
Weakest: [idea + reason]
Hybrid: [new idea]"

codex exec --skip-git-repo-check --ephemeral --sandbox read-only \
  -o "$TMPDIR/codex_r2.txt" "$CRITIQUE_PROMPT" \
  2>"$TMPDIR/codex_r2_err.log" &

gemini -p "$CRITIQUE_PROMPT" \
  > "$TMPDIR/gemini_r2.txt" 2>"$TMPDIR/gemini_r2_err.log" &

wait

[ -s "$TMPDIR/codex_r2.txt" ] || echo "WARNING: Codex R2 empty"
[ -s "$TMPDIR/gemini_r2.txt" ] || echo "WARNING: Gemini R2 empty"

cat "$TMPDIR/codex_r2.txt"
cat "$TMPDIR/gemini_r2.txt"
```

Show all three critiques.

### Round 3 — Synthesis (Claude)

1. Build a consensus table: what each agent called strongest / weakest.
2. Output top-3 ideas ranked by **feasibility × impact** with concrete implementation steps.
3. Formulate a final hybrid idea.

## Saving Results

After synthesis, ask: "Save results?"

If yes — save a summary to your preferred notes location.

## Usage Examples

- `/multibrain How to improve a Twitch chatbot's response system`
- `/multibrain Ideas for monetizing a personal project`
- `/multibrain` (no argument — will ask for topic)
