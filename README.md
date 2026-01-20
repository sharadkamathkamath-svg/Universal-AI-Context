# Universal AI Context

> **Version 1.0** - Unified coding standards across multiple AI coding tools

---

## Overview

This framework provides consistent coding standards across 5+ AI-powered development tools. Edit standards in one place (`.claude/`), and sync to all tools.

```
                    .claude/ (Source of Truth)
                           │
       ┌───────────────────┼───────────────────┐
       │                   │                   │
       ▼                   ▼                   ▼
 .antigravity/       .github/             .cursor/
 (Gemini IDE)      (Copilot)            (Cursor IDE)
       │                   │                   │
       ▼                   ▼                   ▼
    .gpt/             .vscode/
 (ChatGPT)          (VS Code)
```

---

## Supported Tools

| Tool | Config Location | Status |
|------|-----------------|--------|
| **Claude Code** | `.claude/` | Source of Truth |
| **Google Antigravity** | `.antigravity/` | Full agent support |
| **GitHub Copilot** | `.github/copilot-instructions.md` | Custom instructions |
| **Cursor IDE** | `.cursor/rules/` | .mdc rules + @mentions |
| **ChatGPT/Codex** | `.gpt/CONTEXT.md` | Paste-ready context |
| **VS Code** | `.vscode/settings.json` | Editor + Copilot config |

---

## Quick Start

### 1. Copy to Your Project
```bash
cp -r Standards/.claude/ your-project/
cp -r Standards/.github/ your-project/
cp -r Standards/.vscode/ your-project/
# Copy other tool configs as needed
```

### 2. Use with Your Preferred Tool

**Claude Code**: Auto-loads from `.claude/`

**VS Code + Copilot**: Auto-reads `.github/copilot-instructions.md`

**Cursor**: Open project, rules load from `.cursor/rules/`

**ChatGPT**: Paste contents of `.gpt/CONTEXT.md` at session start

**Antigravity**: Agents appear in sidebar from `.antigravity/agents.yaml`

---

## Directory Structure

```
universal-ai-context/
├── README.md                    # This file
│
├── .claude/                     # SOURCE OF TRUTH
│   ├── CLAUDE.md               # Quick reference
│   ├── RULES.md                # Global rules
│   ├── ARCHITECTURE.md         # System architecture
│   ├── agents/                 # 16 specialist agents
│   ├── skills/                 # 42+ skills
│   ├── workflows/              # 11 slash commands
│   └── shared/                 # Shared resources
│
├── .antigravity/               # Google Antigravity IDE
│   ├── agents.yaml             # Agent definitions (Gemini)
│   ├── RULES.md                # Adapted rules
│   └── README.md               # Usage guide
│
├── .github/                    # GitHub Copilot
│   └── copilot-instructions.md # Custom instructions
│
├── .cursor/                    # Cursor IDE
│   ├── cursor.json             # Configuration
│   └── rules/                  # .mdc rule files
│       ├── standards.mdc       # Core standards
│       ├── react-patterns.mdc  # React patterns
│       ├── api-patterns.mdc    # API patterns
│       └── testing-patterns.mdc
│
├── .gpt/                       # ChatGPT/Codex
│   ├── CONTEXT.md              # Paste at session start
│   ├── README.md               # Usage guide
│   └── patterns/               # Quick reference patterns
│
├── .vscode/                    # VS Code
│   ├── settings.json           # Editor + Copilot settings
│   └── extensions.json         # Recommended extensions
│
└── tools/                      # Utilities
    └── generate-configs.py     # Regenerate all configs
```

---

## What Each Tool Gets

| Content | Claude | Antigravity | Copilot | Cursor | ChatGPT |
|---------|--------|-------------|---------|--------|---------|
| **Global Rules** | Full | Full | Condensed | .mdc rules | Paste context |
| **Agents (16)** | Native | YAML config | N/A | N/A | Manual |
| **Skills (42+)** | Full | Reference | Selected | @mentions | Condensed |
| **Workflows (11)** | Slash cmds | Native | N/A | N/A | N/A |
| **Multi-agent** | Native | Manager View | N/A | N/A | N/A |

---

## Keeping Tools in Sync

After modifying `.claude/`, regenerate other configs:

```bash
python tools/generate-configs.py
```

Options:
```bash
# Preview without writing
python tools/generate-configs.py --dry-run

# Generate only specific target
python tools/generate-configs.py --target copilot
python tools/generate-configs.py --target cursor
```

---

## Core Standards (All Tools)

### Clean Code Principles
- **SRP**: Single Responsibility
- **DRY**: Don't Repeat Yourself
- **KISS**: Keep It Simple
- **YAGNI**: You Aren't Gonna Need It

### Naming Conventions
- Variables: `userCount` (reveal intent)
- Functions: `getUserById()` (verb + noun)
- Booleans: `isActive` (question form)
- Constants: `MAX_RETRY_COUNT` (SCREAMING_SNAKE)

### Priority System
| Level | When |
|-------|------|
| P0-GLOBAL | Always (security, correctness) |
| P1-AGENT | Agent-specific context |
| P2-CRITICAL | Performance-critical code |
| P2-HIGH | Production code |
| P2-MEDIUM | General development |
| P2-LOW | Micro-optimizations |

---

## Available Agents (16)

| Agent | Focus |
|-------|-------|
| orchestrator | Multi-agent coordination |
| project-planner | Discovery, task planning |
| frontend-specialist | React, Next.js, UI/UX |
| backend-specialist | API, Node.js, server |
| database-architect | Schema, SQL, Prisma |
| mobile-developer | React Native, Flutter |
| game-developer | Game logic, mechanics |
| devops-engineer | CI/CD, Docker |
| security-auditor | Security review |
| penetration-tester | Security testing |
| test-engineer | Testing, E2E |
| debugger | Bug fixing |
| performance-optimizer | Speed optimization |
| seo-specialist | SEO, meta tags |
| documentation-writer | Technical docs |
| explorer-agent | Codebase analysis |

---

## Tool-Specific Usage

### Claude Code
```bash
# Agents and skills auto-load
# Use slash commands:
/brainstorm    # Socratic discovery
/create        # Create features
/deploy        # Deploy app
/orchestrate   # Multi-agent coordination
```

### GitHub Copilot
- Standards apply automatically to all suggestions
- Reference in comments: `// following clean-code standards`

### Cursor
- Use @mentions: `@standards`, `@react`, `@api`, `@testing`
- Rules auto-apply based on file type

### ChatGPT
1. Paste `.gpt/CONTEXT.md` at session start
2. Reference sections: "Apply react patterns"
3. Use code blocks from `patterns/`

### Google Antigravity
1. Agents appear in Agent Sidebar
2. Select agent for task
3. Use Manager View for multi-agent

---

## Installation

### Per-Project (Recommended)
```bash
# Copy entire universal-ai-context folder
cp -r universal-ai-context/ your-project/universal-ai-context/

# Or copy specific tool configs
cp -r universal-ai-context/.claude/ your-project/.claude/
cp -r universal-ai-context/.github/ your-project/.github/
```

### Global (All Projects)
```bash
# Copy to home directory
cp -r universal-ai-context/.claude/ ~/.claude/
```

---

## Sources

This framework consolidates:
- **Antigravity Kit** - 16 agents, 40 skills, 11 workflows
- **Agent Skills** - 49 React rules, Vercel deployment automation

---

## License

MIT - Use freely in any project.

---

> **Protocol:** Edit `.claude/` → Run `generate-configs.py` → All tools sync
