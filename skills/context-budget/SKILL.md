---
name: context-budget
description: Audits Claude Code context window consumption across agents, skills, MCP servers, and rules. Identifies bloat, redundant components, and produces prioritized token-savings recommendations.
origin: ECC
---

# Context Budget

Audit the context actually used by the selected host and task. Separate the cost of discovery from the cost of loading and running a workflow.

## Inventory

- Record the host, effective model and reported context limit when known. Mark unavailable values as unknown.
- Distinguish instructions in force from other files on disk. Count skill metadata separately from selected bodies, loaded references, agent inputs, conversation history and tool results.
- Check which tool schemas are actually supplied. A configured server or role does not establish usage or token cost.
- Identify duplicate instructions by scope and content. Distinguish identical source copies from repeated loads in one session.

## Measurement and report

Prefer host usage counters or a matching tokenizer. Label file sizes and word-based estimates as proxies. Do not infer remaining context, fixed savings or latency from file counts.

Compare equivalent tasks with the same host, model and starting state. Report observed data, estimates and unknowns separately. Include the verification outcome and any missing safeguards. Recommend reversible changes and measure again before claiming savings.

## Examples

- A short edit reads one workflow. Record its actual body separately from the list of available names and descriptions.
- A server appears in configuration but no schema trace is available. Report the exposure as unknown, not a fixed charge per tool.
