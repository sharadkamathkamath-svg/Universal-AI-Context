# Universal AI Context: A Unified Framework for AI-Driven Development

**Version:** 1.0

## 1. Introduction

Welcome to **Universal AI Context**! This repository provides a powerful, unified framework for defining and enforcing consistent coding standards, best practices, and architectural guidelines across a wide range of AI-powered development tools.

The core philosophy is simple: **write your standards once, and apply them everywhere.** By maintaining a single "source of truth," you can ensure that whether you're using Gemini, Claude, GitHub Copilot, or another assistant, the generated code adheres to the same high-quality, predictable, and maintainable patterns.

This eliminates the "Tower of Babel" problem in AI-assisted development, where each tool might follow different conventions, leading to an inconsistent and messy codebase.

## 2. Core Concepts

### The Source of Truth: `.claude/`

The entire framework revolves around the `.claude/` directory. It is the central repository for all rules, architectural patterns, agent definitions, and specialized "skills." Any changes or additions to your standards should be made here. This "source of truth" approach is the key to maintaining consistency.

### The Synchronization Engine: `tools/generate-configs.py`

This Python script is the heart of the framework's workflow. It reads the content and configurations from the `.claude/` directory and intelligently generates the appropriate configuration files for all other supported tools.

After modifying the source of truth, you simply run the script to propagate those changes:

```bash
# Run this after changing anything in .claude/
python tools/generate-configs.py
```

This ensures that your standards are consistently applied, regardless of the development environment or AI assistant being used.

#### Script Options

You can control the script's behavior with the following flags:

*   **Dry Run:** Preview the changes without actually writing any files.
    ```bash
    python tools/generate-configs.py --dry-run
    ```
*   **Target Specific Tools:** Generate configurations for only one or more specific tools.
    ```bash
    python tools/generate-configs.py --target copilot
    python tools/generate-configs.py --target cursor
    ```

## 3. How to Use This Framework

### Quick Start

1.  **Copy to Your Project:** The easiest way to get started is to copy the configuration directories into your project's root. At a minimum, you'll need `.claude/`, but you should also copy the directories for the specific tools you use.

    ```bash
    # Copy the source of truth
    cp -r universal-ai-context/.claude/ your-project/

    # Copy the configs for the tools you use
    cp -r universal-ai-context/.github/ your-project/   # For GitHub Copilot
    cp -r universal-ai-context/.cursor/ your-project/   # For Cursor IDE
    # ...and so on for other tools.
    ```

2.  **Use Your Tool:** The AI assistants will automatically pick up these configurations.
    *   **Claude:** Auto-loads from `.claude/`.
    *   **VS Code + Copilot:** Reads from `.github/copilot-instructions.md`.
    *   **Cursor:** Rules are loaded from `.cursor/rules/`, and can be invoked with `@` mentions.
    *   **ChatGPT:** You can paste the contents of `.gpt/CONTEXT.md` at the beginning of your session.
    *   **Gemini (Antigravity IDE):** Agents will appear in the sidebar, loaded from `.antigravity/agents.yaml`.

## 4. Supported Tools & Configuration

This framework is designed for interoperability. Here’s a breakdown of the supported tools and where their configurations live:

| Tool | Configuration Location | Status |
| :--- | :--- | :--- |
| **Claude** | `.claude/` | **Source of Truth** |
| **Gemini (Antigravity)** | `.antigravity/` | Full agent support |
| **GitHub Copilot** | `.github/copilot-instructions.md` | Custom instructions |
| **Cursor IDE** | `.cursor/rules/` | `.mdc` rule files |
| **ChatGPT/Codex** | `.gpt/CONTEXT.md` | Paste-ready context |
| **VS Code** | `.vscode/settings.json` | Editor + Copilot settings |

The sync script translates the core rules into the following formats:

| Content | Claude | Gemini (Antigravity) | Copilot | Cursor | ChatGPT |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Global Rules** | Full, native | Full, native | Condensed instructions | `.mdc` rule files | Pasteable context |
| **Agents (16)**| Native support | `agents.yaml` config | N/A | N/A | Manual copy-paste |
| **Skills (42+)**| Full, native | Reference in rules | Key skills included | `@mention` rules | Condensed reference |
| **Workflows (11)**| Native Slash commands | Native support | N/A | N/A | N/A |
| **Multi-agent** | Native support | Manager View | N/A | N/A | N/A |

## 5. Project Structure Deep Dive

Here is a detailed breakdown of the directories and their purposes:

```
universal-ai-context/
├── README.md                    # High-level overview
├── DOCUMENTATION.md             # This file
│
├── .claude/                     # SOURCE OF TRUTH
│   ├── CLAUDE.md               # Quick reference guide for Claude-specific features.
│   ├── RULES.md                # Global rules that apply to all agents and skills.
│   ├── ARCHITECTURE.md         # High-level system architecture principles.
│   ├── agents/                 # Definitions for 16 specialist agents (e.g., backend, security).
│   ├── skills/                 # Over 42 modular "skills" that agents can use (e.g., testing, api-patterns).
│   ├── workflows/              # Pre-defined slash commands for common tasks (e.g., /create, /deploy).
│   └── shared/                 # Shared resources and assets.
│
├── .antigravity/               # For Google's Antigravity IDE (Gemini)
│   ├── agents.yaml             # Agent definitions in YAML format for the IDE's sidebar.
│   ├── RULES.md                # The core rules, adapted for Gemini.
│   └── README.md               # A guide on how to use the standards with Antigravity.
│
├── .github/                    # For GitHub Copilot
│   └── copilot-instructions.md # The custom instructions file Copilot uses to tailor its suggestions.
│
├── .cursor/                    # For the Cursor IDE
│   ├── cursor.json             # IDE-specific configuration for rules and @-mentions.
│   └── rules/                  # Rules are broken down into `.mdc` files that can be @mentioned.
│
├── .gpt/                       # For ChatGPT/Codex
│   ├── CONTEXT.md              # A comprehensive context file to paste at the start of a session.
│   ├── README.md               # Usage instructions for ChatGPT.
│   └── patterns/               # Quick-reference patterns for common tasks.
│
├── .vscode/                    # For Visual Studio Code
│   ├── settings.json           # Recommended editor settings and Copilot configurations.
│   └── extensions.json         # A list of recommended extensions for a consistent environment.
│
└── tools/                      # Utility Scripts
    └── generate-configs.py     # The Python script to sync standards across all tool configurations.
```

## 6. Core Standards

The framework is built on a set of fundamental principles that are applied across all tools.

### Clean Code Principles
- **Single Responsibility Principle (SRP):** Each module or function should do one thing well.
- **Don't Repeat Yourself (DRY):** Avoid duplicating code; abstract and reuse.
- **Keep It Simple (KISS):** Prefer simpler solutions over complex ones.
- **You Aren't Gonna Need It (YAGNI):** Don't add functionality until it's actually required.

### Naming Conventions
- **Variables:** `userCount` (camelCase, revealing intent)
- **Functions:** `getUserById()` (verb + noun)
- **Booleans:** `isActive`, `hasPermission` (question form)
- **Constants:** `MAX_RETRY_COUNT` (UPPER_SNAKE_CASE)

### Priority System

A priority system is used to determine the importance of applying a given rule.

| Level | When to Apply |
| :--- | :--- |
| **P0-GLOBAL** | Always enforced (e.g., security, data correctness).
| **P1-AGENT** | Agent-specific context and instructions.
| **P2-CRITICAL**| Performance-critical code sections.
| **P2-HIGH** | General production code.
| **P2-MEDIUM** | General development and feature work.
| **P2-LOW** | Minor optimizations and stylistic preferences.

## 7. Available Agents

The framework includes 16 pre-defined "specialist agents" that can be invoked to handle specific tasks. This is most powerful in environments like Claude and Antigravity that have native agent support.

| Agent | Focus |
| :--- | :--- |
| **orchestrator** | Coordinates work between multiple other agents. |
| **project-planner** | Discovers requirements and plans implementation tasks. |
| **frontend-specialist** | Handles React, Next.js, UI/UX, and web design. |
| **backend-specialist**| Manages APIs, Node.js, and server-side logic. |
| **database-architect**| Designs schemas, writes SQL, and manages the database. |
| **mobile-developer** | Works with React Native and Flutter. |
| **game-developer**| Focuses on game logic and mechanics. |
| **devops-engineer** | Manages CI/CD pipelines, Docker, and deployment. |
| **security-auditor** | Reviews code for security vulnerabilities. |
| **penetration-tester**| Actively tests for security exploits. |
| **test-engineer** | Writes unit, integration, and E2E tests. |
| **debugger** | Helps identify and fix bugs. |
| **performance-optimizer**| Profiles and optimizes code for speed. |
| **seo-specialist** | Improves search engine optimization. |
| **documentation-writer**| Writes technical documentation. |
| **explorer-agent**| Analyzes and answers questions about the codebase. |

## 8. Contributing & Customization

The power of this framework lies in its flexibility. To customize or extend the standards:

1.  **Modify the Source of Truth:** Make your changes in the `.claude/` directory. You can edit existing rules, add new skills, or even define new agents.
2.  **Run the Sync Script:** After making your changes, run `python tools/generate-configs.py` to update the configurations for all other tools.
3.  **Commit Your Changes:** Commit both your changes to `.claude/` and the newly generated configurations.

This workflow ensures that your custom standards are consistently applied everywhere.

## 9. License

This project is licensed under the MIT License. You are free to use, modify, and distribute it in any project, public or private.
