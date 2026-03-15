# Claude Agent Skills

My learning journey through the [DeepLearning.AI Agent Skills course](https://github.com/https-deeplearning-ai/sc-agent-skills-files), covering how to build and use skills across Claude platforms.

## Course Overview

This course covers practical applications of agent skills across multiple Claude platforms: **Claude.ai**, **Claude Desktop**, **Claude API**, **Claude Code**, and the **Claude Agent SDK**.

## Lessons

| Lesson | Topic | Description |
|--------|-------|-------------|
| **L1 (Part I & II)** | Introduction to Skills | Marketing campaign analysis using skills, CSV data processing, budget reallocation rules |
| **L2** | Foundations | Core concepts and reading materials |
| **L3** | Brand Guidelines & Enhanced Skills | CraftedWell brand guidelines, multi-week campaign analysis, PowerPoint report generation |
| **L4** | Custom Skills | Building custom skills: time-series analysis (Python) and practice question generation (LaTeX/Markdown) |
| **L5** | Skills with Code (API) | Jupyter notebook-based lessons, working with datasets (city data, retail sales), Claude API integration |
| **L6** | Claude Code + Agents | Full Python CLI project ("Task CLI") with Typer/Rich, agent configurations (code-reviewer, test-generator) |
| **L7** | Claude Agent SDK | Multi-agent system with specialized sub-agents (docs researcher, repo analyzer, web researcher) |

## Tech Stack

- **Python 3.13+** - Primary language
- **Jupyter Notebooks** - Interactive lessons
- **LaTeX** - Document generation
- **Typer + Rich** - CLI framework (L6)
- **Claude Agent SDK** - Multi-agent orchestration (L7)

## Getting Started

```bash
# Clone the repo
git clone https://github.com/ashish47/claude-agent-skills.git
cd claude-agent-skills

# For L6 (Task CLI)
cd L6
uv sync
uv run task --help

# For L7 (Multi-Agent System)
cd L7
export ANTHROPIC_API_KEY=your_key_here
uv run python agent.py
```

## Notes

Personal notes and observations are documented in the `notes/` directory.

## Credits

Based on the [DeepLearning.AI Agent Skills course](https://github.com/https-deeplearning-ai/sc-agent-skills-files).
