# VibeDoctor: vibe code checker and security review for AI coding agents

**Control and visibility for AI coding agents. Security, code quality and uptime checks for vibe-coded apps built with Claude Code, Cursor, Codex, Lovable and Bolt.**

[Website](https://vibedoctor.io) · [All checks](https://vibedoctor.io/checks) · [Pricing](https://vibedoctor.io/pricing) · [Blog](https://vibedoctor.io/blog/) · [LinkedIn](https://www.linkedin.com/company/vibedoctor) · [911@vibedoctor.io](mailto:911@vibedoctor.io)

---

## What VibeDoctor does

AI coding agents write code fast. VibeDoctor checks what they write: leaked secrets, vulnerable and made-up packages, security holes, code that is getting hard to change, and a live site that goes down.

Every finding comes with the file, the line and a fix prompt your agent can run. 149+ checks across 21 areas, on your GitHub repository, your live URL, or both.

---

## Products

| Product | What you get |
|---|---|
| [Agent Check](https://vibedoctor.io/products/agent-check) | Security review inside Claude Code, Cursor and Codex: your agent checks the files it changed and fixes what comes back. Nothing to install. |
| [Vibe Check](https://vibedoctor.io/products/vibe-check) | A vibe code scanner for your repository and your live site: one ranked report, with a fix prompt for every finding. |
| [Vibe X-Ray](https://vibedoctor.io/products/vibe-xray) | A map of your codebase: modules, files, functions, how they connect, and how far a change spreads. |
| [Quality Governance](https://vibedoctor.io/products/quality-governance) | How hard each function is to follow, which code is copied, and the checks every pull request must pass. |
| [Know Your Code](https://vibedoctor.io/products/know-your-code) | Short questions about your own code for your team, and which parts only one person knows. |
| [Vibe Story](https://vibedoctor.io/products/vibe-story) | A plain-English walkthrough of what your app does, one function at a time. |
| [Push Scans](https://vibedoctor.io/products/push-scans) | A full scan on every push to main, with what changed explained in plain words. |
| [PR Review](https://vibedoctor.io/products/pr-review) | AI code review notes on each pull request and a quality gate that can block the merge. |
| [Vibe Monitoring](https://vibedoctor.io/products/vibe-monitoring) | Uptime, response time, incidents and SSL for your live site, around the clock. |

---

## What it checks

| Area | Examples |
|---|---|
| **Secrets** | API keys, tokens and private keys committed to the repository |
| **Dependencies** | Known vulnerabilities and malicious packages, with the version that fixes them |
| **AI code mistakes** | Packages that do not exist, unfinished functions, missing error handling |
| **Security** | Unprotected routes, SQL injection, XSS, CORS and cookie settings |
| **Code quality** | TypeScript, JavaScript, Python, Go, Ruby, Java, PHP, Rust, C and C++ |
| **Website** | Performance, accessibility, SEO, security headers, SSL, broken links, console errors |

[See every check](https://vibedoctor.io/checks)

---

## Connect your AI agent (MCP)

Paste one line into your agent:

```
connect to vibedoctor using https://vibedoctor.io/mcp/start
```

Or add the hosted connector in Claude, ChatGPT, Claude Code or Codex. In Claude Code:

```
claude mcp add --transport http vibedoctor https://agent.vibedoctor.io/mcp
```

Setup for each app: [vibedoctor.io/connectors](https://vibedoctor.io/connectors)

Tools: `vibedoctor_check` · `vibedoctor_status` · `vibedoctor_graph` · `vibedoctor_ask` · `vibedoctor_note` · `vibedoctor_projects`

---

## GitHub Action

[VibeDoctor-io/action](https://github.com/VibeDoctor-io/action) sends test coverage from your CI to VibeDoctor and scans for leaked secrets and vulnerable dependencies.

---

## Who it is for

- Teams shipping with AI coding agents who want to see what the agents changed
- CTOs and founders without a dedicated security engineer
- Engineering leads who want one quality bar for every pull request

---

## Start free

**[Start at vibedoctor.io](https://vibedoctor.io)**

Free Week: the full 149+ check scan on one project, three times a day, pushes included. No credit card required. Paid plans: Watch, Guard and Shield, see [pricing](https://vibedoctor.io/pricing).

---

*VibeDoctor is a product of CodeShant Technologies. Servers in Europe. [Privacy](https://vibedoctor.io/privacy) · [Terms](https://vibedoctor.io/terms)*
