# Claude Agent Skills

A collection of custom Claude skills, a CLI application, and a multi-agent research system — exploring how to build practical AI-powered tools using Anthropic's Claude ecosystem.

## Projects

### Custom Skills

Purpose-built skills that extend Claude's capabilities for domain-specific tasks:

- **[Marketing Campaign Analysis](skills/marketing-campaign-analysis/)** — Analyzes multi-channel marketing data with funnel metrics (CTR, CVR), efficiency metrics (ROAS, CPA), and automated budget reallocation recommendations. Integrates with BigQuery for production data pipelines.

- **[Brand Guidelines](skills/brand-guidelines/)** — Enforces brand consistency (colors, typography, tone) across generated documents and presentations. Includes assets and styling rules for automated branded output.

- **[Time Series Diagnostics](skills/time-series-diagnostics/)** — A full diagnostic toolkit with Python scripts for stationarity testing (ADF/KPSS), seasonality decomposition (STL), autocorrelation analysis (ACF/PACF), and automated visualization. Outputs JSON reports and 8 diagnostic plots.

- **[Practice Question Generator](skills/practice-question-generator/)** — Generates structured practice questions (true/false, explanatory, coding, use-case) from lecture notes in LaTeX or Markdown format. Includes question templates and topic-specific examples.

### Task CLI

A command-line task manager built with **Typer** and **Rich**.

```bash
cd task-cli
uv sync
uv run task add "Review PR" --priority high --due 2026-03-20
uv run task list --status pending
uv run task done 1
```

Features: priority levels, due dates, filtered listing, color-coded output, JSON persistence. Includes Claude Code agent configurations for automated code review and test generation.

### Multi-Agent Research System

A multi-agent orchestration system built with the **Claude Agent SDK**. Coordinates three specialized sub-agents:

- **Docs Researcher** — Searches and synthesizes official documentation
- **Repo Analyzer** — Clones and analyzes source code repositories
- **Web Researcher** — Finds articles, tutorials, and community content

```bash
cd multi-agent-research
export ANTHROPIC_API_KEY=your_key
uv run python agent.py
```

Supports optional Notion integration via MCP for knowledge management.

### Skills API Notebook

A [Jupyter notebook](notebooks/skills-api-demo.ipynb) demonstrating programmatic skill usage via the Anthropic Skills API — uploading skills, processing data, and downloading generated reports.

## Tech Stack

- Python 3.13+
- Claude Agent SDK
- Anthropic Skills API
- Typer + Rich (CLI)
- statsmodels, matplotlib (time series analysis)
- MCP (Model Context Protocol)

## Setup

```bash
git clone https://github.com/ashish47/claude-agent-skills.git
cd claude-agent-skills
```

Each sub-project has its own dependencies managed via `uv`. See individual project directories for setup instructions.
