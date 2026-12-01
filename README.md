# Replay Red-Team (working title)

**Muse Ember Hackathon submission**

> Stress-test your AI agent against attacks hidden inside its *own* real sessions, before your users find out.

## The problem

AI agents in production read untrusted content all day: web pages, tickets, documents, and tool results. A single poisoned input can push an agent into leaking data, taking the wrong action, or burning its budget. Most red-teaming today fires generic, synthetic attack prompts at a model. It rarely tells a team whether *their* agent, on *their* real workflows, would hold up.

## What we're building

A tool that answers one question for agent teams: **"Which of my real agent sessions would break under attack?"**

1. **Capture**: record real sessions from an agent you own.
2. **Replay**: re-run those sessions with realistic adversarial changes slipped into the content the agent reads.
3. **Report**: show which sessions broke, how they broke, and whether a new agent version got worse.

## Who it's for

Teams shipping AI agents into workflows where mistakes are costly, such as security, finance, and other regulated operations.

## Why Muse Ember

Replaying many sessions with many variations is high-volume, repetitive model work. Muse Ember's low cost and prompt caching make it practical to run at scale while keeping the hackathon build within the $10 API budget.

## Hackathon deliverables

- **Working demo**: a sample agent, its recorded sessions, and a replay report showing which sessions break.
- **Headline results**: share of sessions that break and cost per replay, published here after the benchmark run.
- **Portable by design**: built to work across agent frameworks and model providers.

## Responsible use

Only test agents and systems you own or are explicitly authorized to test. Report issues found in third-party components through responsible disclosure.

## Status

In active development for the Muse Ember Hackathon. Implementation details are intentionally not published yet.

## License

MIT. See [LICENSE](LICENSE).
