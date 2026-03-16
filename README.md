# Generate Title

> A Claude Code skill for generating optimized, high-CTR YouTube video titles with thumbnail synergy

## What This Does

Analyzes outlier titles from competitor research, applies proven CTR formulas, and generates 3 optimized title options scored across clickability, clarity, content alignment, thumbnail synergy, and uniqueness. Each title comes with a recommended thumbnail pairing concept. Includes anti-clickbait guardrails to ensure titles are honest and deliver on their promise.

## Installation

```bash
git clone https://github.com/{{your_name}}-aif/cc-skill-generate-title.git ~/.claude/skills/generate-title
```

Then invoke with `/generate-title` in Claude Code.

## Prerequisites

- A research brief from `/research-brief` (optional but recommended)
- A video script (optional, for content-alignment checking)

## Required API Keys

| Variable | Purpose |
|----------|---------|
| None | This skill uses Claude Code's built-in model for generation |

## Usage Examples

```bash
# Generate titles for a topic
/generate-title "Claude Code for business automation"

# Generate titles based on existing research
/generate-title --research scripts/my-video/research-brief.md

# Generate titles with script alignment check
/generate-title --script scripts/my-video/script.md --research scripts/my-video/research-brief.md
```

## License

MIT
