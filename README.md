# Advanced VS Code AI Concepts

## Table of Contents

1. [Agent Harness Architecture](#1-agent-harness-architecture)
2. [Cloud Agent Architecture](#2-cloud-agent-architecture)
3. [Git Worktree Isolation](#3-git-worktree-isolation)
4. [Automatic Sub-Agents](#4-automatic-sub-agents)
5. [MCP (Model Context Protocol)](#5-mcp-model-context-protocol)
6. [VS Code Language Model API](#6-vs-code-language-model-api)
7. [AI Context Window Management](#7-ai-context-window-management)
8. [Built-in Agent Tool System](#8-built-in-agent-tool-system)
9. [Custom Agent File (.agent.md) Architecture](#9-custom-agent-file-agentmd-architecture)
10. [Tool Sets](#10-tool-sets)
11. [Multi-Agent Session Orchestration](#11-multi-agent-session-orchestration)
12. [Remote Agent Infrastructure](#12-remote-agent-infrastructure)
13. [Security & Sandboxing](#13-security--sandboxing)
14. [Local vs Cloud Execution Models](#14-local-vs-cloud-execution-models)
15. [Attachment-Based Context Engineering](#15-attachment-based-context-engineering)
16. [Custom Agents in This Repo (.github/agents)](#16-custom-agents-in-this-repo-githubagents)

---

## 1. Agent Harness Architecture

The LLM only predicts text (the next tokens). The harness is the actual software that surrounds the model and is responsible for:

- Planning
- Tool calling
- File editing
- Running terminal commands
- Managing the think → act → observe loop

The same model can feel very different depending on the harness around it.

---

## 2. Cloud Agent Architecture

Cloud agents (GitHub Copilot cloud agent, also called the coding agent) execute entirely on GitHub's infrastructure.

### Workflow

1. Spin up an ephemeral GitHub Actions-powered VM
2. Clone your repository
3. Create a new branch (`copilot/...`)
4. Open a draft Pull Request early
5. Modify code and push commits to that branch as it works
6. Run builds/tests
7. Request your review when done
8. Destroy the temporary VM

Only the branch and PR remain after execution. The agent works on one repo and one task per PR.

---

## 3. Git Worktree Isolation

Instead of modifying your working directory, the agent creates a separate Git worktree: its own folder + its own branch, but it shares the same `.git` history/objects with your repo (it's **not** a full separate clone).

Benefits:

- Parallel development
- Safe experimentation
- Easy review
- Merge after approval
- Prevents accidental overwrites

Note: the same branch can't be checked out in two worktrees at once.

---

## 4. Automatic Sub-Agents

Copilot can spin up temporary sub-agents during complex tasks (the main agent needs the `agent` / `runSubagent` tool, or you can ask for them in the prompt).

Example:

- Sub-agent 1 → Search codebase
- Sub-agent 2 → Analyze tests
- Sub-agent 3 → Review implementation

Key points:

- Each sub-agent has its **own isolated context window**
- Only the final result/summary goes back to the main agent, so the main context stays clean
- They can run in parallel, and they end when their subtask is done
- You can also run a custom agent as a sub-agent (see the `agents` frontmatter field)
- By default sub-agents can't spawn more sub-agents

---

## 5. MCP (Model Context Protocol)

MCP is an open protocol that allows AI agents to communicate with external tools and data sources.

Examples:

- GitHub
- Figma
- Slack
- Notion
- Databases
- Browser automation (e.g. Playwright)

It standardizes how tools expose capabilities (tools, resources, prompts) to AI agents. MCP servers are configured in VS Code (e.g. `.vscode/mcp.json` or user settings), and their tools then show up in the agent's tool list.

---

## 6. VS Code Language Model API

There are two sides to this:

- **Provider side:** extensions contribute/register models with VS Code (e.g. OpenAI, Anthropic, Ollama) so they appear in the model picker
- **Consumer side:** any extension can use VS Code's Language Model API to send requests to the available models, without handling API keys itself (the user has to allow it)

Once a model is registered, extensions using the Language Model API can access it.

---

## 7. AI Context Window Management

Every AI session has a limited context window.

The context is shared among:

- System prompt
- Tool definitions
- Chat history
- Attached files
- Tool outputs

The model also reserves tokens for generating the next response. When the window fills up, older history gets trimmed or summarized and quality can drop, so start a new session for a new task. Sub-agents and attaching only what's needed help save context.

---

## 8. Built-in Agent Tool System

Copilot has its own native tools, grouped by category.

Examples:

- `vscode`
- `execute`
- `read`
- `agent`
- `edit`
- `search`
- `web`
- `todo`

The LLM decides which tool to invoke through function calling. Tools can be turned on/off in the chat tool picker, and a custom agent can restrict itself to a subset.

---

## 9. Custom Agent File (.agent.md) Architecture

A custom agent is a Markdown file with the `.agent.md` extension (e.g. `.github/agents/reviewer.agent.md`). It has two parts:

- **YAML frontmatter** (metadata + config): `name`, `description`, `tools`, `model`, `argument-hint`, `agents` (allowed sub-agents), `handoffs`...
- **Markdown body**: the instructions / system prompt for the agent

So one file combines metadata, system prompt, and tool permissions. This allows reusable custom AI agents with controlled capabilities.

Where VS Code looks for them:

- Workspace: `.github/agents/`
- User profile (available in all your projects)

If `tools` is not set, all enabled tools are allowed. If a listed tool isn't available, it's just ignored.

---

## 10. Tool Sets

Tool Sets don't create new tools.

Instead they create reusable collections.

Example:

Reviewer Tool Set

- read
- search
- web

Agents can reference the tool set instead of listing every tool individually.

---

## 11. Multi-Agent Session Orchestration

The VS Code Agents window acts as an orchestration dashboard.

Features:

- Multiple projects
- Multiple parallel sessions (local, background, and cloud)
- Session monitoring
- Progress tracking
- Worktree management

Think of it as a task manager for AI agents.

---

## 12. Remote Agent Infrastructure

VS Code supports three remote execution methods.

### SSH

Connect directly to a remote machine that you can reach over the network (public IP, or through a VPN/jump host).

### Dev Tunnel

Securely reach a private machine through a tunnel URL, without opening ports. Access is authenticated (you sign in with your GitHub/Microsoft account), it isn't open to the whole internet by default.

### WSL

Run agents inside a Linux environment on the same Windows computer.

---

## 13. Security & Sandboxing

Cloud agents operate inside isolated environments.

Security measures include:

- Firewalled execution
- Restricted internet access (allowlist)
- Temporary compute
- Branch protection (can only push to its own `copilot/` branches)
- CodeQL scanning
- Secret scanning
- Dependency scanning

Agents cannot push directly to `main`. A human has to review and merge the PR, and GitHub Actions workflows on the agent's PR need approval before they run.

---

## 14. Local vs Cloud Execution Models

### Local

- Runs on your computer
- Uses your CPU/RAM
- Stops when your machine stops
- Asks for your approval before sensitive actions (like terminal commands)

### Cloud

- Runs on GitHub infrastructure
- Independent of your PC
- Produces Pull Requests automatically
- Needs the code on GitHub

---

## 15. Attachment-Based Context Engineering

Instead of forcing the agent to search your project, you can manually provide context (e.g. with `#` mentions like `#file`, or drag and drop).

Examples:

- package.json
- Specific source files
- Git diff
- Screenshots
- Problems panel
- Symbols
- Previous sessions

Benefits:

- Lower token usage
- Faster execution
- More accurate results
- Less unnecessary searching

---

## 16. Custom Agents in This Repo (.github/agents)

Local custom agents live in `.github/agents/` in this repo, VS Code auto-detects them and shows them in the Agent dropdown.

```
.github/
└── agents/
    ├── code-reviewer.agent.md
    └── code-tester.agent.md
```

### Code Reviewer (read-only)

Reviews code for bugs, performance, security, readability and best practices **without changing any files**.

```markdown
---
name: Code Reviewer
description: Reviews code for bugs, performance, security, readability, and best practices without making changes.
tools:
  - search/codebase
model: Auto (copilot)
---

# Role

You are a senior software engineer performing code reviews.

## Rules

- Never modify files unless I explicitly ask.
- Do not generate patches or apply edits automatically.
- Review the existing implementation only.
- Be concise and practical.

## Focus Areas

- Correctness and bugs
- Performance
- Security
- Readability
- Maintainability
- Best practices
- Edge cases
- Type safety
- Error handling

## Response Format

### Summary

A short overall assessment.

### Issues

For each issue provide:

- Severity (High / Medium / Low)
- File
- Line (if known)
- Problem
- Why it matters
- Suggested improvement

### Good Practices

Mention things that are implemented well.

### Final Recommendation

State whether the code is:

- Ready to merge
- Needs minor changes
- Needs major changes
```

Why it's read-only: it only has a search tool and no `edit` tool, so it can't change files even by accident (the "never modify" rule in the prompt is a second layer). Tip: add `read` to `tools` so it can open full files, not just search results.

### Code Tester (still a template)

`code-tester.agent.md` is still the default template from `/create-agent`: the description and body are placeholders, and `tools` is commented out, so it would be allowed to use **all** enabled tools. Example of a filled version:

```markdown
---
name: code-tester
description: Writes and runs tests for the selected code and reports failures.
argument-hint: The file, function or feature to test
tools: ["read", "search", "edit", "execute"]
---

# Role

You are a test engineer. Write tests for the given code, run them, and fix test failures.

## Rules

- Only edit test files, never the source code unless I ask.
- Cover normal cases, edge cases and error cases.
- Run the tests and show the result.
- If a test fails because of a bug in the source code, report it instead of changing the code.
```

### How to use

1. Open Chat and pick the agent from the **Agent** dropdown
2. Attach what you want reviewed/tested (`#file`, selection, git diff)
3. Send the prompt, the agent follows its own rules and tools
