# Advanced VS Code AI Concepts

## 1. Agent Harness Architecture
The LLM only predicts text. The harness is the actual software that surrounds the model and is responsible for:
- Planning
- Tool calling
- File editing
- Running terminal commands
- Managing the think → act → observe loop

---

## 2. Cloud Agent Architecture
Cloud agents execute entirely on GitHub's infrastructure.

### Workflow
1. Spin up an ephemeral GitHub Actions VM
2. Clone your repository
3. Create a new branch
4. Modify code
5. Run builds/tests
6. Push changes
7. Open a Pull Request
8. Destroy the temporary VM

Only the branch and PR remain after execution.

---

## 3. Git Worktree Isolation
Instead of modifying your working directory, the agent creates a completely separate Git worktree.

Benefits:
- Parallel development
- Safe experimentation
- Easy review
- Merge after approval
- Prevents accidental overwrites

---

## 4. Automatic Sub-Agents
Copilot can automatically create temporary AI workers during complex tasks.

Example:
- Sub-agent 1 → Search codebase
- Sub-agent 2 → Analyze tests
- Sub-agent 3 → Review implementation

They work in parallel and disappear after the task completes.

---

## 5. MCP (Model Context Protocol)
MCP is a protocol that allows AI agents to communicate with external tools.

Examples:
- GitHub
- Figma
- Slack
- Notion
- Databases
- Browser automation

It standardizes how tools expose capabilities to AI agents.

---

## 6. VS Code Language Model API
Provider extensions register models with VS Code.

Examples:
- OpenAI
- Anthropic
- Ollama

Once registered, any extension using VS Code's Language Model API can access those models.

---

## 7. AI Context Window Management
Every AI session has a limited context window.

The context is shared among:
- System prompt
- Tool definitions
- Chat history
- Attached files
- Tool outputs

The model also reserves tokens for generating the next response.

---

## 8. Built-in Agent Tool System
Copilot has its own native tools.

Examples:
- read
- edit
- search
- execute
- browser
- todo
- vscode

The LLM decides which tool to invoke through function calling.

---

## 9. agent.md Architecture
`agent.md` combines three things into one file:

- Metadata
- System Prompt
- Tool Permissions

This allows reusable custom AI agents with controlled capabilities.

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
- Multiple parallel sessions
- Session monitoring
- Progress tracking
- Worktree management

Think of it as a task manager for AI agents.

---

## 12. Remote Agent Infrastructure
VS Code supports three remote execution methods.

### SSH
Connect directly to a remote machine with a public IP.

### Dev Tunnel
Expose a private machine securely through a temporary public endpoint.

### WSL
Run agents inside a Linux environment on the same Windows computer.

---

## 13. Security & Sandboxing
Cloud agents operate inside isolated environments.

Security measures include:
- Firewalled execution
- Restricted internet access
- Temporary compute
- Branch protection
- CodeQL scanning
- Secret scanning
- Dependency scanning

Agents cannot push directly to `main`.

---

## 14. Local vs Cloud Execution Models

### Local
- Runs on your computer
- Uses your CPU/RAM
- Stops when your machine stops

### Cloud
- Runs on GitHub infrastructure
- Independent of your PC
- Produces Pull Requests automatically

---

## 15. Attachment-Based Context Engineering
Instead of forcing the agent to search your project, you can manually provide context.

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