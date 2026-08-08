# LangWatch Agent Plugin

The LangWatch plugin for coding agents: session hooks that record which repository and branch each agent session works on, plus LangWatch skills.

This repository is populated automatically from the LangWatch monorepo on each plugin release. Do not open pull requests here; changes belong in https://github.com/langwatch/langwatch under plugins/langwatch.

Install for Claude Code:

```
claude plugin marketplace add langwatch/agent-plugin
claude plugin install langwatch@langwatch
```

Or let the LangWatch CLI set it up: run `langwatch claude`.
