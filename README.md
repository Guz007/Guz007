## Ricardo — full-stack engineer, quant systems, LLM tooling

I build agentic developer tooling and quantitative trading systems. Most of my
work happens on **Windows 11 + Git Bash** — the platform nearly every
agentic-coding guide assumes you don't use. A lot of what I publish is the
Windows-native answer to a problem that only has a macOS writeup.

Open to **contract / remote** work: AI code evaluation, LLM tooling, backend and
data systems.

### Selected work

| Project | What it is |
|---|---|
| [claude-code-os-plugin](https://github.com/Guz007/claude-code-os-plugin) | Context-engineering discipline for Claude Code, packaged as an installable plugin. 6 model-invoked skills + 3 commands: memory hygiene, CLAUDE.md bootstrap, adversarial review, token discipline. |
| [claude-win-doctor](https://github.com/Guz007/claude-win-doctor) | Preflight diagnostics for Claude Code on Windows. Twelve checks for the failures whose error messages name the wrong cause — CRLF shebangs, MSYS path rewriting, symlink `EPERM`, UTF-16 config files. Zero deps. |
| [bomsweep](https://github.com/Guz007/bomsweep) | Finds and fixes UTF-16 and BOM-prefixed text files that PowerShell silently creates. Detects BOM-less UTF-16 by NUL distribution. Zero deps, works as a CI gate. |
| [ronin-monorepo](https://github.com/Guz007/ronin-monorepo) | TypeScript monorepo — marketing site plus a precision nutrition calculator. |
| [matchpack](https://github.com/Guz007/matchpack) | Multi-tiered packing layout system in TypeScript. |

Also maintain private systems I can walk through on request: a live-market
quantitative trading engine (Python, ccxt, multi-venue, supervised paper
execution), a Telegram signal ingest pipeline with LLM parsing and per-channel
trust scoring, and a Kalshi negative-risk arbitrage scanner.

### Stack

**Languages** Python 3.11+, JavaScript (Node 24, ESM), TypeScript, SQL, Bash/PowerShell
**AI/LLM** Claude API and Agent SDK, MCP servers, RAG, local inference (Ollama), prompt and context engineering
**Backend** FastAPI, Express, Postgres, Redis, async task pipelines
**Quant** ccxt, pandas, backtesting frameworks, market microstructure, prediction markets
**Tooling** Docker, GitHub Actions, pytest, `node --test`, ruff, Playwright

### Writing

I publish the problems that cost me a day and had no existing writeup — mostly
Windows-native agentic coding, LLM tool integration, and trading infrastructure.

### Contact

guzmachine@gmail.com
