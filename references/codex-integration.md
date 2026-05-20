# Codex integration — routing personas through OpenAI's Codex CLI

The panel architecture works best with **heterogeneous model families** (per the research-backed design principles). Routing some personas through Codex (GPT) instead of Claude is the single biggest upgrade to the system's signal quality.

This doc covers: when to use Codex critics, how the dispatch works, the exact CLI invocation, troubleshooting, and example cross-family persona configurations.

## Why route personas through Codex

The design-principles.md doc lays out why heterogeneity matters: Zhang et al 2025 showed homogeneous debate often underperforms single-agent CoT. Same-family critics (all Claude or all GPT) collapse toward a shared training-data prior. Cross-family critics catch what each other miss.

Concrete examples where Codex catches what Claude misses:
- **Code idioms** — Claude and GPT have different training distributions on which patterns "look right." Stylistic concerns one catches the other might not.
- **Library knowledge** — different snapshots of npm/PyPI ecosystems. Codex tends to know more recent JS/TS idioms; Claude has stronger Python ML coverage.
- **Reasoning style** — Claude leans toward longer step-by-step justification; GPT often returns terser direct answers. Both have value.
- **Self-preference bias** — when the synthesizer is Claude judging Claude critics, it silently overweights the Claude critics. Adding Codex critics + a Codex synthesizer (or vice versa) breaks this.

The single highest-value role to put on Codex: **the synthesizer**. If your critics are Claude (via Agent subagent dispatch), make the synthesizer Codex to defeat self-preference bias. Or invert it.

## When NOT to use Codex critics

- The Codex CLI dispatch is **synchronous and shell-based**. You can run several in parallel via background Bash jobs, but it's clumsier than the Agent subagent's native parallelism.
- Codex has its own context model and tool use — instructing it to write to a specific file path works, but it sometimes produces extra explanatory text alongside. Worth flagging in the synthesizer's prompt.
- Codex use costs money on the OpenAI side (not your Claude Code Max quota). You're paying twice if you mix.

For most panel runs, **2-3 Claude critics + 1-2 Codex critics + Codex synthesizer** is the sweet spot.

## Invocation pattern

Once Codex CLI is installed and working:

```bash
codex exec "Your full prompt here, including system context + evidence + write-target instruction"
```

The orchestrator's job (when a persona has `provider: codex`):

1. **Assemble the prompt locally** — concatenate the persona system prompt, the shared rules from personas.md, the evidence (or evidence file paths), and the write target
2. **Write the prompt to a temp file** — saves shell-escaping headaches
3. **Invoke** `codex exec "$(cat prompt.txt)" > critique-output.md` via Bash
4. **Optionally wrap in background** — `codex exec ... > ... &` for parallel dispatch
5. **Validate the output** — Codex sometimes prepends/appends explanation; trim or accept

The orchestrator should treat the output file the same as any Claude critic's output — the skeptic and synthesizer don't need to know which provider produced which critique.

## Example cross-family panel — code-review

A `code-review-mixed` set that routes some critics through Codex:

```yaml
# In personas.md, define a new set:
## set: code-review-mixed

- security:           provider: claude  (sonnet via Agent)
- performance:        provider: codex   (gpt-5 via codex CLI)
- maintainability:    provider: claude  (sonnet via Agent)
- junior-comprehension: provider: codex   (gpt-5 via codex CLI)
- skeptic:            provider: codex   (gpt-5 via codex CLI; cross-family)
- synthesizer:        provider: claude  (opus via Agent; cross-family from majority of critics)
```

This gives you:
- 2 Claude critics + 2 Codex critics (true model-family diversity)
- A skeptic from the minority family (Codex) so it argues against the Claude critics with a different prior
- A synthesizer from the majority-critic family (Claude/Opus) but a different TIER (Opus vs critics' Sonnet) for residual diversity

Per the synthesizer's job, having Codex critics + Claude Opus synthesizer means the synthesizer is judging cross-family AND cross-tier — maximum anti-self-preference defense.

## Practical orchestrator flow

When the orchestrator (Claude Code with the /panel skill) encounters a persona with `provider: codex`:

1. **Build the prompt file** — assemble persona system prompt + shared rules + evidence references + output instructions into a single text file:
   ```
   panel-output/<run-id>/codex-prompt-<persona>.txt
   ```

2. **Dispatch via Bash** — use the Bash tool with `run_in_background: true` for parallel runs:
   ```bash
   codex exec "$(cat panel-output/run/codex-prompt-security.txt)" > panel-output/run/critique-security.md
   ```

3. **Poll or wait** — Claude Code's harness will notify when each background Bash job completes

4. **Continue orchestration** — once all critics (Claude + Codex) have written their critique files, dispatch the skeptic; then the synthesizer

## Troubleshooting

### `codex` command not found

```bash
which codex
# If empty, install:
npm install -g @openai/codex@latest
```

### `spawn ENOENT` on the vendored binary

Symptom:
```
Error: spawn /opt/homebrew/lib/node_modules/@openai/codex/.../codex ENOENT
```

The npm wrapper points to a vendored native binary that's missing (incomplete install or a postinstall script failed). Fix:

```bash
npm install -g @openai/codex@latest --force
```

If still broken, manually clear and reinstall:
```bash
npm uninstall -g @openai/codex
rm -rf /opt/homebrew/lib/node_modules/@openai/codex
npm install -g @openai/codex@latest
```

### Codex authentication

`codex` reads auth from `~/.codex/auth.json` (OAuth ChatGPT login) or `OPENAI_API_KEY` env var. If you've been using the Codex desktop app, the OAuth should already be cached. Verify:

```bash
codex auth status  # or equivalent in your version
```

If unauthed:
```bash
codex login
```

### `codex exec` produces extra commentary alongside the critique

Codex sometimes prepends/appends meta-text like "Here is the critique you requested..." or wraps output in code fences. Two mitigations:

1. In the persona prompt, add: `Output ONLY the Markdown critique. Do not include any preamble, explanation, or code fences around the response.`
2. In the orchestrator's post-processing, strip any text before the first `#` heading or after the last `---` separator.

### Codex token costs

Codex uses your OpenAI API budget (when authed with an API key) or your ChatGPT subscription (when OAuth'd). Per-run cost depends on model and prompt size — typical panel critic at ~25K input + ~3K output:
- GPT-5: roughly $0.10-0.20 per critic
- GPT-5-mini: roughly $0.02-0.04 per critic

If you're tight on budget, route only the SYNTHESIZER through Codex (1 call, biggest anti-self-preference value) and keep critics on Claude via Max subscription.

## Provider mixing strategies

By goal:

| Goal | Suggested mix |
|---|---|
| Max heterogeneity, max cost | All 4-6 critics: 3 Claude + 3 Codex; Skeptic: Codex; Synthesizer: Claude Opus |
| Defeat self-preference bias only | All Claude critics; Synthesizer: Codex |
| Cost-sensitive but want diversity | 4 Claude critics; Skeptic: Claude; Synthesizer: Codex |
| Speed-sensitive | All Claude critics via Agent (parallel); Synthesizer: Codex |
| Comparing model families | Run same panel twice, once all-Claude, once all-Codex; diff the backlogs |

## Future: MCP-based Codex tool

When OpenAI ships a stable Codex MCP server, the panel orchestrator could call Codex personas the same way it calls Agent subagents — no shell-out, native parallelism, structured tool responses. Until then, `codex exec` via Bash is the pattern.

If you build an MCP wrapper for Codex (or find one that's stable), the only change needed to this skill is updating the orchestrator section in SKILL.md to use the MCP tool instead of shell-out. The persona configs don't change.
