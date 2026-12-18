# External Agent Orchestration & Agent Lab — Future Roadmap

Status: concept / backlog, not implemented.

## Vision
RCommander is the primary coordinator of independent workers (RC native, Codex CLI, Goose, Hermes, and future agents), not a mandatory runtime for their internal work. Workers retain their native tools and can continue independently when supported. RC reconciles their status after reconnect.

## Architecture
- Agent registry: runtime, version, executable/endpoint, provider, model/version, context settings, tools, permissions, cost and availability.
- Runtime adapters: CLI/PTY, structured output/API, and MCP where appropriate. MCP tool interoperability alone does not guarantee lifecycle control.
- Task contract: submit, observe, checkpoint, pause/cancel if supported, resume if supported, complete/fail, evidence and artifact handoff. Explicit capability negotiation and graceful degradation.
- Observability: process exit, stdout/stderr, structured tool calls when exposed, git changes, tests, resources, token/cost telemetry when available. Terminal output cannot reveal all internal reasoning or hidden actions.
- Security: explicit user authorization, scoped permissions, workspace isolation, secrets protection, egress review, audit log and no bypass of runtime safeguards.
- Git orchestration: per-agent worktrees, short-lived branches, PR/CI gates, conflict detection, ownership ledger, reconciliation with origin/main.

## Agent Lab / Qualification
- Standardized benchmark tasks: basic code search, implementation with tests, cross-module bug, unfamiliar repository analysis, interruption and resumption.
- Experiment A: same pinned Ollama model/version, prompt, context, sampling, hardware and task across multiple agent runtimes; log deviations from controlled conditions.
- Experiment B: same runtime/tools/task with different models.
- Repeat randomized task variants and trials to reduce luck, caching and contamination; include held-out tasks and avoid production secrets.
- Metrics: correctness and hidden tests, completion rate, time, token/cost, tool reliability, safety, intervention count, recovery and handoff quality. Do not reward command count or lines changed.
- Profile each runtime × model × toolset combination; store evidence and uncertainty, not a universal 'best agent' label.
- Export privacy-reviewed, versioned JSON results; community sharing opt-in only.

## Delivery slices
1. Registry and manually editable profiles.
2. Minimal CLI and API adapters with capability negotiation.
3. Isolated benchmark runner and reproducible fixtures.
4. Structured telemetry and scorecards.
5. Multi-agent task scheduler, worktree/PR coordinator and recovery.
6. Evidence-based recommendations, repeat qualification after upgrades.

## Acceptance and cautions
Never run untrusted benchmark tasks on production disks or privileged hosts. Do not equate visible CLI output with full supervision. Verify individual integrations and terms before claiming support. Preserve user override of profiles and default prompts. Distinguish planned, implemented and verified features.
