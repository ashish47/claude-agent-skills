# Notes

## Skills Architecture

- A SKILL.md file defines structured instructions, references, and expected outputs
- Skills are portable across Claude.ai, Claude Desktop, and other compatible apps via an open standard
- Skills can embed executable code (Python scripts), not just prompt instructions
- Reference files within skills give Claude access to domain-specific knowledge

## Time Series Diagnostics

- Built a full diagnostic pipeline: data quality checks, distribution stats, stationarity tests, seasonal decomposition
- ADF and KPSS tests complement each other — ADF tests for unit root, KPSS tests for trend stationarity
- STL decomposition cleanly separates trend, seasonal, and residual components
- ACF/PACF patterns directly inform model selection (AR vs MA vs ARIMA)
- Box-Cox transform recommendations help stabilize variance before modeling

## Task CLI Design Decisions

- Typer handles argument parsing and subcommand routing cleanly
- Rich tables with color-coded priorities make output scannable
- JSON persistence at `~/.task/tasks.json` keeps it simple — no database overhead
- Claude Code agents (code-reviewer, test-generator) automate development workflow on the codebase itself

## Multi-Agent Orchestration

- Separating agents by tool access (web search vs. repo analysis vs. docs) prevents context pollution
- The main agent delegates and synthesizes rather than doing everything itself
- MCP integration (Notion) extends agent capabilities without changing core architecture
- Each sub-agent has a focused system prompt — specificity beats generality for agent performance

## Ideas

- Build a custom skill for automated code review with project-specific style guides
- Extend the multi-agent system with a database researcher sub-agent
- Add MCP server integration for Slack or Linear to the research agent
- Create a skill that generates API documentation from source code
