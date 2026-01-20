# Google Antigravity IDE Configuration

> Adapted from Claude Code Standards Framework for Gemini 3 models

---

## Structure

```
.antigravity/
├── agents.yaml        # Agent definitions (Gemini format)
├── RULES.md           # Global rules (adapted from .claude/)
├── README.md          # This file
└── skills/            # Skills (symlinked/copied from .claude/skills/)
```

---

## Usage

### Agent Sidebar
1. Open Antigravity IDE
2. Click Agent icon in sidebar
3. Select agent for your task
4. Agent rules auto-load

### Manager View (Multi-Agent)
1. Click Manager icon
2. Use `orchestrator` as coordinator
3. Launch parallel agents
4. View synthesis results

### Available Agents (16)
| Agent | Use For |
|-------|---------|
| orchestrator | Multi-agent coordination |
| project-planner | Planning, task breakdown |
| frontend-specialist | React, Next.js, UI |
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

## Syncing with .claude/

This configuration is generated from `.claude/` (source of truth).

To sync after changes to `.claude/`:
```bash
python tools/generate-configs.py
```

---

## Skills

Skills are shared between Claude Code and Antigravity.

For Antigravity, create symlinks or copy from `.claude/skills/`:
```bash
# Windows (Admin PowerShell)
New-Item -ItemType SymbolicLink -Path ".antigravity\skills" -Target ".claude\skills"

# macOS/Linux
ln -s ../.claude/skills .antigravity/skills
```

---

## Priority System

| Level | When |
|-------|------|
| P0-GLOBAL | Always (RULES.md) |
| P1-AGENT | Agent activated |
| P2-CRITICAL | Performance-critical |
| P2-HIGH | Production code |
| P2-MEDIUM | General dev |
| P2-LOW | When needed |

---

## Source

- **Framework**: Claude Code Standards Framework
- **Version**: 1.0
- **Source of Truth**: `.claude/`
