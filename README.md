# Fatih Serbest

**Software engineer building LLM agents, retrieval systems and the infrastructure around them.**

I’m based in Istanbul. My background is in software development and penetration testing, and most of my project time now goes into agent memory, retrieval, tool use and local models. Security shapes how I build: the first question on every project is how it could be abused.

[Website](https://www.fatihserbest.com) · [LinkedIn](https://www.linkedin.com/in/fatihserbestt/) · [Résumé](https://www.fatihserbest.com/cv/FatihSerbest_EN_CV.pdf) · [Email](mailto:fatihxserbest@gmail.com)

## Selected projects

### [TIRPAN](https://github.com/fthsrbst/TIRPAN) — autonomous pentest agent

My graduation project. A ReAct loop picks and runs 30+ security tools (Nmap, Metasploit, sqlmap, Nuclei) on its own, but every step stays inside a fixed scope, a set of guardrails and a one-click kill switch. A coordinator and seven specialist agents turn findings into CVSS v3.1-scored HTML/PDF reports. 681 tests.

*Python · FastAPI · React · LLM agents*

### [Mnema](https://github.com/fthsrbst/mnema) — one memory for every AI agent

A self-hosted MCP + REST server that lets Claude Code, Cursor, Codex and opencode share the same decisions, documents and project maps. Hybrid search fuses SQLite FTS5 (BM25) and sqlite-vec with Reciprocal Rank Fusion, and memory syncs across devices.

*TypeScript · Node.js · SQLite · MCP · RAG*

### [Praxion](https://github.com/fthsrbst/praxion) — an agent that learns Minecraft by playing

Instead of calling a large model for every move, Praxion turns what it learns into skills: code it writes, tests and keeps, so it needs the model less the more it plays. Packet client, world model and reflex layers in Rust; test harness in Python. First demo in progress.

*Rust · Python · LLM agents*

### [Clipse](https://github.com/fthsrbst/clipse) — clipboard sync with no server and no account

Syncs everything you copy directly between your own machines: mDNS + QUIC on the LAN, a Tailscale tailnet away from home, end-to-end encrypted. Passwords, API keys and card numbers are dropped at capture and never written.

*Rust · Tauri · QUIC · SQLite FTS5*

### [lmstudio-ollama-mcp](https://github.com/fthsrbst/lmstudio-ollama-mcp) — a coding agent for local models

A local-first coding agent for LM Studio, Ollama and llama.cpp, with hardware-aware parallel sub-agents. Published on npm.

*TypeScript · Local inference · MCP*

## Background

- **B.Eng. in Software Engineering**, Beykoz University, 2026.
- **Vitriol — penetration testing intern**, Jan–Jun 2026. Web application and internal network assessments, reconnaissance, manual validation and reporting.
- **Aras Kargo — software engineering intern**, Jan–Aug 2024. An internal equipment inventory system in Python and MongoDB.
- **Training:** AI Software Development Program (320 h, softITo), CyberWarFare Labs AD-RTS and WEB-RTA.

I mainly work with **Python, TypeScript, Rust, FastAPI, SQLite, PostgreSQL + pgvector, Docker and Linux**.
