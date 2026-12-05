<div align="center">

# Hi, I'm Ypsilon 👋

**I build self-hosted tools and AI agents that keep personal data where it belongs: with its owner.**

![Cloudflare Workers](https://img.shields.io/badge/Cloudflare%20Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![SQLite](https://img.shields.io/badge/D1%20%2F%20SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![MCP](https://img.shields.io/badge/Model%20Context%20Protocol-6E56CF?style=flat-square)
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white)
![iOS Shortcuts](https://img.shields.io/badge/iOS%20Shortcuts-000000?style=flat-square&logo=apple&logoColor=white)

</div>

---

### What I work on

I like small, sharp systems: one user, one purpose, security by architecture instead of by promise. Lately that means two things: connecting AI assistants to real-world data through **read-only MCP servers**, so the model can analyze everything and change nothing, and designing **multi-agent systems** where specialists collaborate and someone actually decides.

### Projects

| Project | What it is | Stack |
|---|---|---|
| [**M.I.D.A.S.**](https://github.com/YpsiIon/midas) | Self-hosted personal finance tracker with automatic Apple Pay capture. No bank scraping, no aggregators. | Workers · D1 · Access · iOS Shortcuts |
| [**GENESIS**](https://github.com/YpsiIon/genesis) | AI studio that takes an idea to a brand, project or company: a Director agent that decides, five specialists that hand off work, gated roadmap and whiteboard. | Claude Code · Subagents · Markdown + JSON |
| [**V.I.C.T.O.R. MCP**](https://github.com/YpsiIon/victor-mcp) | Read-only MCP server that lets Claude analyze your finances without being able to modify them. | Workers · MCP · OAuth 2.1 · RPC bindings |

### How I build

- **Read-only by construction.** If a component shouldn't write, it gets no write path at all.
- **One way in.** Every service sits behind a single authenticated entry point, verified twice.
- **Your data, your account.** Self-hosted on infrastructure you control, no third-party data brokers.
- **Documented like someone else will run it.** Architecture, security model and demo data in every repo.

---

<div align="center">
<sub>Open to feedback, issues and ideas on any of the projects above.</sub>
</div>
