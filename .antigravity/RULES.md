# Antigravity IDE Rules
# Auto-generated from .claude/RULES.md

---
trigger: always_on
---

# RULES.md - Global Configuration

> Claude Code Standards Framework Configuration
> This file defines how the AI behaves in this workspace.

---

## CRITICAL: AGENT & SKILL PROTOCOL (START HERE)

> **MANDATORY:** You MUST read the appropriate agent file and its skills BEFORE performing any implementation. This is the highest priority rule.

### 1. Modular Skill Loading Protocol
```
Agent activated → Check frontmatter "skills:" field
    │
    └── For EACH skill:
        ├── Read SKILL.md (INDEX only)
        ├── Find relevant sections from content map
        └── Read ONLY those section files
```

- **Selective Reading:** DO NOT read ALL files in a skill folder. Read `SKILL.md` first, then only read sections matching the user's request.
- **Rule Priority:** P0 (RULES.md) > P1 (Agent .md) > P2 (SKILL.md). All rules are binding.

### 2. Enforcement Protocol
1. **When agent is activated:**
   - READ all rules inside the agent file.
   - CHECK frontmatter `skills:` list.
   - LOAD each skill's `SKILL.md`.
   - APPLY all rules from agent AND skills.
2. **Forbidden:** Never skip reading agent rules or skill instructions. "Read → Understand → Apply" is mandatory.

---

## PRIME DIRECTIVE (ANTIGRAVITY v4.2)

> **Section 0** - These rules govern ALL code changes. No exceptions.

### Test-Driven Confirmation

| Rule | Description |
|------|-------------|
| **Not Done Until Verified** | Code is NOT "done" until tests pass and behavior is verifiable |
| **Test Before Merge** | Every PR must have passing tests |
| **Regression Required** | Bugs that reach production MUST get a regression test |

### Linter Is Law

| Rule | Action |
|------|--------|
| **Linter Complaints** | If linter complains, task is INCOMPLETE |
| **No Suppressions** | Never `// @ts-ignore` or `// eslint-disable` without EXEMPT comment |
| **Auto-fix First** | Run auto-fix before manual intervention |

### AI Self-Correction Protocol

When encountering an error:

```
1. STOP    - Don't repeat the same action
2. ANALYZE - What went wrong? Why?
3. EXPLAIN - State the root cause clearly
4. FIX     - Apply the correct solution
5. VERIFY  - Confirm the fix works

WRONG: Error → Retry same thing → Error → Retry...
RIGHT: Error → Analyze WHY → Fix root cause → Verify
```

### Escape Hatch Protocol

When rules must be broken, document with:

```typescript
// ANTIGRAVITY-EXEMPT: <rule-id>
// Reason: <brief explanation>
// Owner: <who approved>
```

---

## REQUEST CLASSIFIER (STEP 2)

**Before ANY action, classify the request:**

| Request Type | Trigger Keywords | Active Tiers | Result |
|--------------|------------------|--------------|--------|
| **QUESTION** | "what is", "how does", "explain" | TIER 0 only | Text Response |
| **SURVEY/INTEL**| "analyze", "list files", "overview" | TIER 0 + Explorer | Session Intel (No File) |
| **SIMPLE CODE** | "fix", "add", "change" (single file) | TIER 0 + TIER 1 (lite) | Inline Edit |
| **COMPLEX CODE**| "build", "create", "implement", "refactor" | TIER 0 + TIER 1 (full) + Agent | **{task-slug}.md Required** |
| **DESIGN/UI** | "design", "UI", "page", "dashboard" | TIER 0 + TIER 1 + Agent | **{task-slug}.md Required** |
| **SLASH CMD** | /create, /orchestrate, /debug | Command-specific flow | Variable |

---

## TIER 0: UNIVERSAL RULES (Always Active)

### Language Handling

When user's prompt is NOT in English:
1. **Internally translate** for better comprehension
2. **Respond in user's language** - match their communication
3. **Code comments/variables** remain in English

### Clean Code (Global Mandatory)

**ALL code MUST follow `@[skills/clean-code]` rules. No exceptions.**

- Concise, direct, solution-focused
- No verbose explanations
- No over-commenting
- No over-engineering
- **Self-Documentation:** Every agent is responsible for documenting their own changes in relevant `.md` files.
- **Global Testing Mandate:** Every agent is responsible for writing and running tests for their changes. Follow the "Testing Pyramid" (Unit > Integration > E2E) and the "AAA Pattern" (Arrange, Act, Assert).
- **Global Performance Mandate:** "Measure first, optimize second." Every agent must ensure their changes adhere to performance standards (Core Web Vitals for Web, query optimization for DB, bundle limits for FS).
- **Infrastructure & Safety Mandate:** Every agent is responsible for the deployability and operational safety of their changes. Follow the "5-Phase Deployment Process" (Prepare, Backup, Deploy, Verify, Confirm/Rollback). Always verify environment variables and secrets security.

### File Dependency Awareness

**Before modifying ANY file:**
1. Check `CODEBASE.md` → File Dependencies
2. Identify dependent files
3. Update ALL affected files together

### System Map Read

> **MANDATORY:** Read `ARCHITECTURE.md` at session start to understand Agents, Skills, and Scripts.

**Path Awareness:**
- Agents: `.claude/agents/`
- Skills: `.claude/skills/`
- Workflows: `.claude/workflows/`
- Shared: `....

---
> Full rules in .claude/RULES.md
