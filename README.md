# AI Agent Spec

Spec an LLM agent's job, tools, autonomy, guardrails, and human approval points before build.

## What it does

An LLM agent is not a workflow with a model bolted on. It decides which tool to call, in what order, and when to stop, which makes it powerful and easy to over-permission. This skill defines the job, non-goals, tools, autonomy, guardrails, and where a human must approve. Most failed agent projects start open-ended, with no limit on what the agent can read, write, or send.

## When to use

**Use when:**
- A process needs judgement, free-form input, or tool choice.
- A team wants an agent that reads, drafts, or answers with tools.
- Permissions and escalation must be fixed before build.

**Do not use when:**
- The process is deterministic; use `n8n-workflow-spec`.
- The task is retrieval only; use `rag-knowledge-base-builder` for the corpus.
- No human can review high-risk actions.

Trigger phrases: "design an AI agent", "agent that replies to enquiries", "agent that triages tickets", "agent guardrails".

## Works with

Claude Code, OpenAI Codex, OpenCode, and any Agent Skills-compatible tool.

## Install

This is a text-only Agent Skill. It needs no API keys, scripts, or services.

| Tool | User-level install | Project-level install |
|---|---|---|
| Claude Code | `~/.claude/skills/ai-agent-spec` | `.claude/skills/ai-agent-spec` |
| OpenAI Codex | `~/.agents/skills/ai-agent-spec` | `.agents/skills/ai-agent-spec` |
| OpenCode | `~/.config/opencode/skills/ai-agent-spec` | `.opencode/skills/ai-agent-spec` |
| Other Agent Skills tools | your tool's skills directory | your project's skills directory |

### Claude Code

```bash
git clone https://github.com/Kohimedia/ai-agent-spec.git ~/.claude/skills/ai-agent-spec
```

### OpenAI Codex

```bash
git clone https://github.com/Kohimedia/ai-agent-spec.git ~/.agents/skills/ai-agent-spec
```

Older Codex builds read `~/.codex/skills/ai-agent-spec` instead. If Codex does not
detect the skill, enable skills in `~/.codex/config.toml`:

```toml
[features]
skills = true
```

### OpenCode

```bash
git clone https://github.com/Kohimedia/ai-agent-spec.git ~/.config/opencode/skills/ai-agent-spec
```

### Other agents

Place this folder wherever your agent loads `SKILL.md` files. The skill is
model-agnostic and follows the Agent Skills standard.

## Example

Labelled sections: `## Agent Brief`, `## Job & Non-Goals`, `## Tools`, `## Autonomy & Approval`, `## Guardrails`, `## Memory & Data`, `## Observability`, `## Handoffs`.

Worked example (fictional): Dapur Nusantara Catering in Shah Alam wants an agent to handle WhatsApp enquiries about menus, minimum order, and available dates. It may read the menu and calendar and draft a reply in BM or English; it may not confirm a booking, quote a discount, or take payment.

| Tool | Purpose | Access | Approval |
|---|---|---|---|
| Menu lookup | Read dishes and packages | Read-only | None |
| Calendar availability | Read open dates | Read-only | None |
| Draft reply | Compose BM/EN response | No send | Human sends |
| Enquiry record | Save a draft enquiry | Write, draft only | Human confirms |

Autonomy: draft-with-approval. Guardrails: no dietary-allergy advice beyond listing ingredients; no discount beyond published packages; escalate complaints and custom requests; if the calendar is unavailable, say so. The agent never sends the message; staff review and send.

## What's inside

- `SKILL.md` — the skill instructions.
- `references/sources.md` — sources used, with dates.
- `examples/example-output.md` — a worked example.
- `evals/cases.yaml` — 10 evaluation cases.

## Evaluation

This skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. See
`evals/README.md` and `evals/results/summary.md`.

Status: passed 10/10 cases (mean score 97.4) on 2026-12-06.

## Regional notes

- Malaysia-first: WhatsApp and email dominate, BM and English are both expected, and a small team usually names one reviewer.
- Personal data is subject to PDPA; minimise, redact, require a lawful basis. Health and financial data need explicit handling.
- The agent must not give legal, tax, medical, or financial advice; route those to a qualified person.
- Security: no auto-send or auto-publish; least-privilege tools; no secrets in prompts, memory, or logs; no arbitrary shell or code execution by the agent.

**Portability notes (SEA):** channel mix, language expectations, and regulator change by country; keep the architecture, swap the local rules.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).
