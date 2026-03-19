# 🔬 First Principles Analysis — AI Agent Skill

A structured thinking framework that strips away inherited assumptions and rebuilds understanding from ground truth. Built as an [OpenClaw](https://openclaw.ai) / Claude agent skill.

## What It Does

When you ask for an analysis, this skill forces a rigorous 5-phase decomposition:

1. **Assumption Extraction** — surfaces consensus, hidden, authority, temporal, correlation, scale, and survivorship assumptions
2. **Stress Testing** — tests each assumption for provability, inversion, boundary conditions, source validity, and incentive alignment
3. **Ground Truth Foundation** — identifies only what survives as provably true
4. **Reconstruction** — rebuilds understanding from scratch, highlighting what changes vs. conventional thinking
5. **Decision Framework** — translates insights into action (what to do, stop doing, monitor)

## Usage

### With OpenClaw

Install the skill, then trigger with:

```
/firstprinciples <topic>
```

Or ask naturally: *"Break down [topic] using first principles"*

### Manual Installation

Copy the `SKILL.md` file into your agent's skills directory:

```bash
# OpenClaw
cp -r first-principles/ ~/.openclaw/skills/

# Or any agent framework that supports skill files
cp first-principles/SKILL.md /your/agent/skills/first-principles/SKILL.md
```

### Without an Agent Framework

The `SKILL.md` file contains the complete methodology. You can paste it into any LLM's system prompt or use it as a structured thinking template.

## Example Topics

- Investment theses (*"Should I buy Bitcoin?"*)
- Career decisions (*"Is an MBA worth it?"*)
- Product strategy (*"Should we build or buy?"*)
- Market analysis (*"Is remote work here to stay?"*)
- Technical architecture (*"Do we need microservices?"*)
- Life decisions (*"Should I move to a new city?"*)

## Why First Principles?

Most analysis starts from conventional wisdom and adjusts at the margins. First principles analysis starts from zero and builds up. The difference:

| Conventional | First Principles |
|---|---|
| "Everyone says X, so X is probably true" | "Is X provably true? Under what conditions?" |
| Adjusts existing beliefs | Rebuilds from ground truth |
| Fast but inherits errors | Slower but catches hidden assumptions |
| Confirms what you already think | Reveals what you're missing |

## License

MIT — use it however you want.

## Author

[Omer Diri](https://github.com/omerldiri) — Built with [OpenClaw](https://openclaw.ai)
