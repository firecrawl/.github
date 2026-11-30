<div align="center">
  <img src="https://raw.githubusercontent.com/firecrawl/firecrawl/main/img/firecrawl_logo.png" alt="Firecrawl Logo" height="120">
  
  <h3>Knowledge infrastructure to make your agents smarter</h3>
  <p>Firecrawl connects your agents to the web, and to <a href="https://alexandria.firecrawl.dev">Alexandria</a>, our library of everything else.</p>
  
  <a href="https://firecrawl.dev">
    <img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get Started">
  </a>
  <a href="https://docs.firecrawl.dev">
    <img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation">
  </a>
  <a href="https://discord.com/invite/gSmWdAkdwd">
    <img src="https://img.shields.io/badge/💬_Join_Discord-5865F2?style=for-the-badge" alt="Discord">
  </a>
</div>

<br>

<div align="center">
  <a href="https://github.com/firecrawl/firecrawl/blob/main/LICENSE">
    <img src="https://img.shields.io/github/license/firecrawl/firecrawl" alt="License">
  </a>
  <a href="https://github.com/firecrawl/firecrawl/stargazers">
    <img src="https://img.shields.io/github/stars/firecrawl/firecrawl?style=social" alt="GitHub Stars">
  </a>
  <a href="https://pepy.tech/project/firecrawl-py">
    <img src="https://static.pepy.tech/badge/firecrawl-py" alt="Python Downloads">
  </a>
  <a href="https://x.com/firecrawl">
    <img src="https://img.shields.io/twitter/follow/firecrawl?style=social" alt="Follow on X">
  </a>
</div>

---

## Why Firecrawl?

People now hand their agents real jobs, not just questions. On the open web alone, an agent sees only part of the picture. Firecrawl gives it the live web and the sources behind it.

On the web, your agent can search, read any page and act on it. In Alexandria, it calls data providers for company filings, court records, research papers and more, and gets the answer from the source. It's one account and one key, and it works in the tools you already use.

**Try it now**, with no signup or API key:

```bash
npx -y firecrawl-cli@latest scrape https://firecrawl.dev
```

## What Firecrawl does

| Endpoint | Job |
| --- | --- |
| **Search** | Find fresh, relevant sources from the live web in one call. Same call can scrape them. |
| **Scrape** | Get any page as clean Markdown or structured JSON. Works on JavaScript-heavy and dynamic pages. |
| **Parse** | Convert PDFs and documents into usable text. |
| **Crawl** | Walk a site to build a corpus. |
| **Map** | Discover site structure fast. |
| **Interact** | Click, scroll, fill, log in, wait. For when Scrape isn't enough. |
| **Alexandria** | Firecrawl Alexandria. Data providers your agent can call, like company filings, court records and research papers. |

One API, one output format, one compliance posture. Token-efficient Markdown by default, with headers, footers, and ads stripped. Plus JSON extraction with schemas, summary mode, highlight mode, and question mode.

## Built for production

- **Compliance-grade by default.** ZDR, DPA, US data residency, SOC 2 Type 2. Built for buyers who can't store payloads.
- **Direct support and shared Slack.** Every enterprise pilot ships with a named success engineer.

## Our Core Ecosystem

### Main Repository
<a href="https://github.com/firecrawl/firecrawl">
  <img align="right" src="https://img.shields.io/github/stars/firecrawl/firecrawl?style=for-the-badge&logo=github&logoColor=white&label=Stars&color=FF6B35" alt="Stars">
</a>

**[firecrawl](https://github.com/firecrawl/firecrawl)**  
The core API, self-hosted server and SDKs.

<br clear="right"/>

### Cloud API
<a href="https://firecrawl.dev">
  <img align="right" src="https://img.shields.io/badge/Cloud_API-FF6B35?style=for-the-badge&logo=cloud&logoColor=white" alt="Cloud API">
</a>

**[Firecrawl](https://firecrawl.dev)**  
The production interface. Get an API key and start running Search, Scrape, Parse, Crawl, Map, Interact and Alexandria in minutes. Reliable, scalable, compliance-grade by default.

<br clear="right"/>

### Alexandria
<a href="https://alexandria.firecrawl.dev">
  <img align="right" src="https://img.shields.io/badge/Alexandria-FF4D00?style=for-the-badge&logo=bookstack&logoColor=white" alt="Alexandria">
</a>

**[Firecrawl Alexandria](https://alexandria.firecrawl.dev)**  
Firecrawl Alexandria is a library of data providers for your agents. Filings, court records, research papers and more, from the source, not a page about it. Same account, same key.

<br clear="right"/>

### Firecrawl Local
<a href="https://github.com/firecrawl/firecrawl/tree/main/apps/local">
  <img align="right" src="https://img.shields.io/badge/Local-333333?style=for-the-badge&logo=rust&logoColor=white" alt="Firecrawl Local">
</a>

**[Firecrawl Local](https://github.com/firecrawl/firecrawl/tree/main/apps/local)**  
One binary on your own machine. Clean Markdown, an MCP server for your agent, and the Firecrawl API on localhost.

```bash
cargo install firecrawl-local
```

<br clear="right"/>

### MCP Server
<a href="https://github.com/firecrawl/firecrawl-mcp-server">
  <img align="right" src="https://img.shields.io/badge/MCP_Server-4A90E2?style=for-the-badge&logo=server&logoColor=white" alt="MCP Server">
</a>

**[firecrawl-mcp-server](https://github.com/firecrawl/firecrawl-mcp-server)**  
Firecrawl MCP server. Search, scrape and interact with the web, plus Firecrawl Alexandria, our library of everything else, from Claude Code, Cursor, Antigravity or any MCP client.

<br clear="right"/>

### CLI
<a href="https://github.com/firecrawl/cli">
  <img align="right" src="https://img.shields.io/badge/CLI-50C878?style=for-the-badge&logo=gnubash&logoColor=white" alt="CLI">
</a>

**[firecrawl/cli](https://github.com/firecrawl/cli)**  
Search, scrape, interact, crawl, and map directly from the terminal. One command sets up the CLI, authenticates, and installs Firecrawl skills across every detected AI coding agent:

```bash
npx -y firecrawl-cli@latest init --all --browser
```

<br clear="right"/>

### Skills
<a href="https://github.com/firecrawl/skills">
  <img align="right" src="https://img.shields.io/badge/Skills-9061FF?style=for-the-badge&logo=anthropic&logoColor=white" alt="Skills">
</a>

**[firecrawl/skills](https://github.com/firecrawl/skills)**  
Drop-in skills for Claude Code, Cursor, and OpenAI Codex following the [Agent Skills](https://agentskills.io) format. Teach AI coding agents how to use the Firecrawl CLI for live web work and how to integrate `/scrape`, `/search`, `/interact`, and `/parse` into application code.

<br clear="right"/>

### Workflows
<a href="https://github.com/firecrawl/firecrawl-workflows">
  <img align="right" src="https://img.shields.io/badge/Workflows-EB3424?style=for-the-badge&logo=workflow&logoColor=white" alt="Workflows">
</a>

**[firecrawl/firecrawl-workflows](https://github.com/firecrawl/firecrawl-workflows)**  
Repeatable Firecrawl-powered deliverables: deep research, SEO audits, QA reports, lead lists, knowledge bases, competitive intel, dashboard reporting, and design-system extraction. Use when an agent should produce a finished artifact, not just call an API.

<br clear="right"/>

## Who builds with Firecrawl

- **AI agent builders** shipping research agents, RAG systems, sales and lead enrichment, competitive intelligence, KYC/AML, and investor research through the API and SDKs.
- **AI agent operators** running Firecrawl through Claude Code, Cursor, Antigravity, Lovable, n8n, Make, and Zapier.
- **Enterprise and frontier teams** running Firecrawl at production scale with batch, crawl, ZDR, and security-review requirements.

## Community & Support

<div align="center">
  <a href="https://discord.com/invite/gSmWdAkdwd">
    <img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord">
  </a>
  <a href="https://x.com/firecrawl">
    <img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X">
  </a>
  <a href="https://www.linkedin.com/company/104100957/">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
  </a>
  <a href="https://github.com/firecrawl/firecrawl/discussions">
    <img src="https://img.shields.io/badge/GitHub_Discussions-181717?style=for-the-badge&logo=github&logoColor=white" alt="Discussions">
  </a>
  <a href="https://docs.firecrawl.dev">
    <img src="https://img.shields.io/badge/Documentation-4A90E2?style=for-the-badge&logo=book&logoColor=white" alt="Documentation">
  </a>
</div>

---

<div align="center">
  <p>
    <strong>Knowledge infrastructure to make your agents smarter.</strong><br>
    <a href="https://firecrawl.dev">Get your API key</a> and start in minutes.
  </p>
  
  <br>
  
  <a href="https://github.com/firecrawl/firecrawl">Star the main repo</a> • 
  <a href="https://firecrawl.dev/playground">Try the playground</a> • 
  <a href="https://docs.firecrawl.dev">Read the docs</a>
</div>
