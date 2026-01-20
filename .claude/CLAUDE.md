# Claude Code Standards Framework

> **Version 1.0** - Consolidated AI Agent Capability Expansion Toolkit
> Combining Antigravity Kit breadth with Agent Skills depth.

---

## Quick Start

```
.claude/
├── ARCHITECTURE.md    # Full system map (agents, skills, workflows)
├── RULES.md           # Global rules and protocols
├── agents/            # 16 specialist agents
├── skills/            # 42+ skills (including merged React/Deployment)
├── workflows/         # 11 slash commands
├── shared/            # Shared resources (UI/UX data)
└── tools/             # Build and validation tools
```

---

## Core Documents

| Document | Purpose | When to Read |
|----------|---------|--------------|
| `ARCHITECTURE.md` | Full system map with all agents, skills, workflows | Session start |
| `RULES.md` | Global rules, protocols, enforcement | Always active |

---

## Agents (16)

Specialist AI personas for different domains.

| Agent | Focus |
|-------|-------|
| `orchestrator` | Multi-agent coordination |
| `project-planner` | Discovery, task planning |
| `frontend-specialist` | Web UI/UX, React, Next.js |
| `backend-specialist` | API, business logic |
| `database-architect` | Schema, SQL, Prisma |
| `mobile-developer` | iOS, Android, React Native |
| `game-developer` | Game logic, mechanics |
| `devops-engineer` | CI/CD, Docker |
| `security-auditor` | Security compliance |
| `penetration-tester` | Offensive security |
| `test-engineer` | Testing strategies |
| `debugger` | Root cause analysis |
| `performance-optimizer` | Speed, Web Vitals |
| `seo-specialist` | Ranking, visibility |
| `documentation-writer` | Manuals, docs |
| `explorer-agent` | Codebase analysis |

---

## Workflows (11)

Invoke with `/command`:

| Command | Description |
|---------|-------------|
| `/brainstorm` | Socratic discovery |
| `/create` | Create new features |
| `/debug` | Debug issues |
| `/deploy` | Deploy application |
| `/enhance` | Improve existing code |
| `/orchestrate` | Multi-agent coordination |
| `/plan` | Task breakdown |
| `/preview` | Preview changes |
| `/status` | Check project status |
| `/test` | Run tests |
| `/ui-ux-pro-max` | Design with 50 styles |

---

## Key Skills

### Merged Skills (Enhanced)

| Skill | Sources | Features |
|-------|---------|----------|
| `react/` | AG Kit + Vercel | Patterns + 49 performance rules |
| `deployment/` | AG Kit + Vercel | Principles + automation scripts |

### Core Skills

| Category | Skills |
|----------|--------|
| **Frontend** | react, nextjs-best-practices, tailwind-patterns, frontend-design, ui-ux-pro-max |
| **Backend** | api-patterns, nodejs-best-practices, nestjs-expert, python-patterns |
| **Database** | database-design, prisma-expert |
| **Testing** | testing-patterns, webapp-testing, tdd-workflow |
| **Security** | vulnerability-scanner, red-team-tactics |
| **DevOps** | deployment, docker-expert, server-management |
| **Architecture** | app-builder, architecture, plan-writing |

---

## Priority System

| Level | Description | When |
|-------|-------------|------|
| P0-GLOBAL | Universal rules | Always (RULES.md) |
| P1-AGENT | Agent-specific | Agent activated |
| P2-CRITICAL | High-impact patterns | Performance-critical |
| P2-HIGH | Important patterns | Production code |
| P2-MEDIUM | Good practices | General dev |
| P2-LOW | Micro-optimizations | When needed |

---

## Skill Loading Protocol

```
User Request → Match Skill Description → Load SKILL.md
                                             ↓
                                     Read references/
                                             ↓
                                     Read scripts/
```

**Selective Reading:** Read SKILL.md first, then only sections matching the request.

---

## Installation

### Per-Project
Copy `.claude/` to your project root.

### Global
Copy to `~/.claude/` for availability across all projects.

---

## Sources

This framework consolidates:
- **Antigravity Kit** - 16 agents, 40 skills, 11 workflows
- **Agent Skills** - 49 React rules, Vercel deployment automation

---

> **Protocol:** Read → Understand → Apply
