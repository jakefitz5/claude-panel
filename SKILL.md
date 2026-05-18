---
name: panel
description: "Use when the user says 'run a panel', 'panel review', 'panel <domain>' (e.g. 'panel pr-review', 'panel incident', 'panel model-review', 'panel ui-ux', 'panel architecture'), 'multi-persona review', 'multi-lens review', or wants brutal multi-perspective AI analysis of something. Spawns 4-6 independent expert subagents in parallel to evaluate evidence through orthogonal lenses, runs an adversarial skeptic that argues against their findings, then synthesizes into a prioritized backlog with preserved dissent. Use for: code/PR review, incident debugging, model-performance review, architecture decisions, UI/UX critique, strategy decisions — any problem where a single perspective is insufficient. Read references/personas.md for pre-built persona sets and references/design-principles.md for the research-backed reasoning."
---

# /panel — Multi-Persona Evidence-Grounded Review

A reusable workflow for any decision/review/debug problem where one viewpoint isn't enough. Spawns 4-6 expert subagents in parallel, each evaluating the same evidence through a different orthogonal lens, then runs an adversarial skeptic and a dissent-preserving synthesizer.

Research-backed: heterogeneous critics + skeptic + preserved dissent has been shown to beat single-LLM analysis ([Du et al](https://arxiv.org/abs/2305.14325), [Liang et al](https://arxiv.org/abs/2305.19118), [Stop Overvaluing MAD](https://arxiv.org/abs/2502.08788)). Caveats and failure modes documented in references/design-principles.md.

## Invocation

```
panel <set-name> [evidence-path-or-description]
```

Examples:
- `panel pr-review src/foo.py` — multi-lens review of one file (or pass a PR diff path)
- `panel incident-debug logs/error.log` — incident response panel
- `panel model-review` — prediction-model performance panel
- `panel ui-ux <url-or-capture-dir>` — UI/UX critique (works best with a structured evidence pack)
- `panel architecture docs/proposal.md` — ADR review of a design doc
- `panel strategy` — business/strategy decision review
- `panel custom` — interactive: user describes domain + provides personas inline

If no set is named, ask the user which persona set to use and offer the pre-built options.

## Orchestration steps

1. **Parse invocation** — extract `<set-name>` and `<evidence>` from the user's message
2. **Verify the set exists** — open `references/personas.md` and find the matching section. If the user typed a non-existent set, list the available sets and ask which one (or "custom")
3. **Locate evidence** — read the path the user provided, OR ask if not provided. If domain-specific evidence is required (e.g. for `model-review`, fresh stats), gather it before dispatching
4. **Choose an output directory** — default `<cwd>/panel-output/<timestamp>_<set-name>/`. Create it
5. **Dispatch independent critics IN PARALLEL** — for each persona in the set (except the skeptic), spawn an Agent subagent (general-purpose, sonnet model) in a SINGLE message with multiple tool calls. Each agent gets:
   - The persona's system-prompt content (from references/personas.md)
   - Read-only access to the evidence
   - Instructions to write to `<output-dir>/critique-<persona>.md`
   - HARD constraint: DO NOT read other critique-*.md files, DO NOT modify source, DO NOT run mutating commands
6. **Wait for all critics to complete** — they run concurrently
7. **Dispatch the skeptic** — spawns AFTER the others. Reads all critique-*.md + original evidence. Argues against. Writes `<output-dir>/critique-skeptic.md`
8. **Dispatch the synthesizer** — uses OPUS model (different from critics' sonnet to avoid self-preference bias). Reads original evidence + all critique-*.md including skeptic's. Writes `<output-dir>/backlog.md`
9. **Read backlog.md and present** — show the TL;DR, the top 3-5 items, where to find the full file, and what the synthesizer flagged as evidence gaps

## Safety constraints (always apply)

- READ-ONLY by default. Every dispatched subagent must be told explicitly that it can only read evidence + write its own critique file. No modifying source, no running mutating commands, no navigating live sites without an allowlist.
- Audit log all subagent calls (model, persona, duration, tokens reported back).
- If the synthesizer makes a specific factual claim about user systems/configs (Stripe wiring, deployment behavior, etc.), flag the claim explicitly in your summary so the user can verify before acting.

## Cost (via Max subscription Agent tool)

Per panel run, approximately:
- 4 parallel sonnet critics × ~25K tokens each = ~100K
- 1 sonnet skeptic = ~50K
- 1 opus synthesizer = ~80K
- **Total ~230K tokens of Max quota per panel**

For paid API users, ~$0.55/run with Sonnet critics + Opus synth, or ~$1.50/run all-Opus.

## Failure modes to watch for

1. **A persona makes a confident factual claim about user systems** — e.g. recommending "no card required on signup" when the synthesizer doesn't actually know how Stripe is wired. Always flag specific factual claims in the final summary.
2. **All critics agree on something the skeptic doesn't catch** — sycophancy across critics. Re-read the skeptic's review carefully; if they explicitly endorse a consensus, that's stronger signal than absence-of-disagreement.
3. **Inflated severity** — e.g. counting incomplete/passes alongside violations and reporting a 10x larger number. Read the skeptic's "wrong or weak" section before trusting numerical claims.
4. **Tool capture artifacts misdiagnosed as bugs** — e.g. a mid-animation screenshot interpreted as a real layout bug. Verify with runtime inspection before treating tool output as truth.

## Custom personas (extending)

To add a new persona set, append a section to `references/personas.md` following the structure of existing sets. A persona set needs:
- 4-6 critic personas (independent, orthogonal lenses)
- A skeptic persona (sees others' outputs, argues adversarially)
- Synthesizer config (always Opus by default, with a section saying what to weight per lens)

The shared rules (anti-sycophancy, anti-vagueness, anti-prompt-injection) are codified in references/design-principles.md and should be included in every persona's system prompt.
