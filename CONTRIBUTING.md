# Contributing to Standards

Thank you for your interest in contributing! This project aims to create a unified standard for AI coding assistants.

## ⚠️ The Golden Rule: The Source of Truth

**Please Read This Before Submitting a Pull Request**

This project uses a unique architecture where the `.claude/` directory is the **Single Source of Truth**.

*   **DO NOT** edit files in `.cursor/`, `.github/`, `.gpt/`, `.antigravity/`, or `.vscode/` directly.
*   **DO** edit files in `.claude/`.
*   **DO** run the generation script to update the other directories.

If you edit a generated file (like `.cursor/rules/standards.mdc`) directly, your changes will be overwritten the next time the script is run.

## Workflow for Contributors

1.  **Fork and Clone** the repository.
2.  **Make your changes** in the `.claude/` directory.
    *   To change global rules: Edit `.claude/RULES.md`
    *   To add a skill: Add/Edit files in `.claude/skills/`
    *   To change an agent: Edit `.claude/agents/`
3.  **Run the Sync Script**:
    ```bash
    python tools/generate-configs.py
    ```
    Verify that the changes have propagated to the other directories (e.g., check that the new rule appears in `.cursor/rules/standards.mdc`).
4.  **Commit Changes**: Include both your source changes (in `.claude`) and the generated updates in your commit.
5.  **Submit a Pull Request**.

## Adding New Tools

If you want to add support for a new AI tool (e.g., JetBrains AI, Tabnine):

1.  Create a new directory for the tool (e.g., `.jetbrains/`).
2.  Update `tools/generate-configs.py` to include a new generator function for that tool.
3.  Run the script to verify the output.

## Reporting Issues

If you find a bug or have a suggestion, please open an issue. Since this project defines coding standards, "bugs" might include:
*   Conflicting rules.
*   Outdated practices.
*   Syntax errors in generated configuration files.
