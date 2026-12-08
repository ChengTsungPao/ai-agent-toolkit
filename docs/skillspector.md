# SkillSpector

**Package:** [`skillspector`](https://github.com/NVIDIA/skillspector)
(NVIDIA, Apache-2.0). Installed with `uv tool` from GitHub, runs locally.
Free; the optional LLM pass uses your own provider key.

## What it does

Answers "is this skill safe to install?" for Claude Code, Codex, Gemini CLI
and MCP skills. Point it at a `SKILL.md`, a skill folder, a Git URL, a URL or
a zip. It runs 71 patterns in 17 categories: prompt injection, data
exfiltration, privilege escalation, supply chain (typosquatting, unpinned
dependencies, package-source redirection, OSV.dev CVE lookups), excessive
agency, memory poisoning, tool misuse, anti-refusal, trigger abuse, dangerous
code (AST + taint), YARA signatures, and MCP tool poisoning / least privilege.

Output: a 0-100 risk score, severity, recommendation and findings, as
terminal text, JSON, Markdown or SARIF. A baseline file suppresses accepted
findings so re-scans show only new ones.

It is the first tier of NVIDIA's Verified Skills pipeline.

## vs. Cloudflare security-audit-skill

SkillSpector checks a skill for malicious intent and risky patterns before
install, in seconds. Cloudflare's security-audit skill is a multi-agent,
multi-phase vulnerability audit of a codebase; it treats installing a
same-user plugin as trusted, so it does not look for trojans.

## Setup

`setup.py install skillspector` runs
`uv tool install --python 3.13 "skillspector[mcp] @ git+https://github.com/NVIDIA/skillspector.git"`.
Python 3.13 is pinned because `yara-python` ships no 3.14+ wheels.
`setup.py wire <harness>` registers `skillspector mcp` (stdio).

On machines with Windows Application Control (WDAC), the unsigned native
modules (`yara-python`, `ormsgpack`) may be blocked; use WSL or the repo's
Dockerfile instead.

### LLM pass (optional)

Static analysis needs no key. For the semantic pass set
`SKILLSPECTOR_PROVIDER` (`anthropic`, `openai`, `gemini`, `ollama`,
`claude_cli`, ...) and that provider's key, or pass `--no-llm`. The MCP tool
`scan_skill` defaults to `use_llm=true`; pass `use_llm=false` when no provider
is configured.

## Use

```sh
skillspector scan ./SKILL.md --no-llm
skillspector scan ~/.claude/skills/ --recursive --no-llm --format markdown
skillspector scan https://github.com/owner/repo --no-llm --format json --output report.json
```

MCP tool: `scan_skill(target, use_llm, output_format, include_report)` returns
`risk_score`, `severity`, `recommendation`, `safe_to_install` and `findings`.

The HTTP MCP transport (`--transport http`) has no authentication; keep it on
`127.0.0.1` if you use it.
