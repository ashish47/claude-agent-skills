# Learning Log

## Key Takeaways

### L1 - Introduction to Skills
- Skills provide structured instructions that guide Claude's behavior for specific tasks
- A SKILL.md file defines the skill with instructions, references, and expected outputs
- Skills can dramatically improve output quality vs. ad-hoc prompting

### L2 - Foundations
- Understanding the open standard behind skills
- Skills are portable across Claude.ai, Claude Desktop, and other compatible AI applications

### L3 - Brand Guidelines & Enhanced Skills
- Skills can embed brand guidelines (tone, colors, logos) for consistent outputs
- Reference files within skills allow Claude to access domain-specific knowledge
- Enhanced skills build upon basic ones with richer context

### L4 - Custom Skills
- Time-series analysis skill: wraps Python scripts for automated data analysis
- Practice question generation: uses LaTeX templates for formatted educational content
- Custom skills can include executable code, not just instructions

### L5 - Skills with Code (API)
- Using the Claude API programmatically with skills
- Working with real datasets (city data, retail sales)
- Combining skills with Jupyter notebooks for interactive workflows

### L6 - Claude Code + Agents
- Building a full CLI application (Task CLI) with Claude Code
- Agent configurations define specialized behaviors (code review, test generation)
- Skills in Claude Code live under `.claude/skills/`

### L7 - Claude Agent SDK
- Multi-agent architecture with specialized sub-agents
- Docs researcher, repo analyzer, and web researcher work in coordination
- The main agent orchestrates sub-agents for complex research tasks
- Optional MCP integration (e.g., Notion) extends agent capabilities

## Ideas for Future Projects
- Build a custom skill for my own workflow
- Create a multi-agent system for a specific use case
- Experiment with MCP server integration
