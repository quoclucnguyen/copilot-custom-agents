# Copilot Custom Agents

This repository stores custom agents for GitHub Copilot.

The goal is to keep reusable agent definitions in one place so they can be copied into the tool or environment where you want to use them.

## Repository Structure

Custom agent files are stored in:

```text
.github/agents/
```

Each file in that directory represents one custom agent.

## How To Use

Use the agent files manually:

1. Choose the agent file you want to use from `.github/agents/`.
2. Copy that agent file into the `agents` folder of the tool you want to use.
3. Restart or reload the tool if needed so it can detect the new agent.

## Example

If you want to use an agent from this repository in another tool, copy a file like this:

```text
.github/agents/tdd-planerr.agent.md
```

into that tool's `agents` directory.

## Notes

- This repository is intended as a personal or team collection of custom agents.
- Agent files are kept in plain Markdown so they are easy to read, edit, and version control.
