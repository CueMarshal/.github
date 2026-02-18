# CueMarshal

A self-hosted, Git-centric AI software development platform. Gitea is the single source of truth. A Conductor orchestrates all work. Specialized agents powered by OpenCode execute SDLC tasks. LiteLLM provides intelligent LLM routing with automatic fallback. MCP servers unify tool access for both automated agents and human users.

## Core Principles

1. **Gitea is the single source of truth.** Every project, task, code change, and status update lives in Gitea as repositories, issues, pull requests, and labels.
2. **Git Flow execution model.** All work follows a strict branch-based lifecycle: issue created, branch opened, code written by agent, PR submitted, review by agent, merge by Conductor.
3. **Conductor + Agents architecture.** The Conductor decomposes tasks and assigns them to specialized SDLC agents (architect, developer, reviewer, tester, devops, docs). Agents execute via OpenCode in Gitea runners.
4. **MCP as the universal tool layer.** Three MCP servers (Gitea, Conductor, System) provide structured tool interfaces used by both automated agents in runners (stdio) and the mobile chat handler (HTTP/SSE).
5. **Automated model selection.** The Conductor analyzes task complexity and selects the optimal LLM tier. LiteLLM handles provider routing, fallback on rate limits, and cost tracking.
6. **Self-improvement.** When runners are idle, the system scans its own codebase for improvement opportunities and executes them through the standard Git Flow pipeline.

## Architecture

```
User (Mobile App)
         |
    Conductor (TypeScript) ── Redis/BullMQ
         |          |
    MCP Servers    LLM Gateway (LiteLLM)
    ├── Gitea MCP      ├── Anthropic
    ├── Conductor MCP   ├── OpenAI
    └── System MCP      ├── Ollama (local)
         |              └── Other providers
    Gitea Server ── PostgreSQL
         |
    Runners (Gitea Act Runner + OpenCode + MCP)
    ├── Developer Agent
    ├── Reviewer Agent
    ├── Tester Agent
    ├── Architect Agent
    └── DevOps Agent
```
