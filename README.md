# mmcode

AI Coding Agent in Rust — TUI interattiva e modalità headless.

Port in Rust di [kimi-code](https://github.com/MoonshotAI/kimi-code) (TypeScript),
concentrato su un CLI agent standalone: singolo binario, veloce, senza dipendenze
al runtime.

## Installazione

Scarica il binario della tua piattaforma dalle [Release](https://github.com/supermarco74/mmcode/releases), oppure usa il
comando di aggiornamento integrato:

```bash
mmcode --upgrade
```

I binari sono serviti da [route60.easytaskflow.app](https://route60.easytaskflow.app).
Il comando `mmcode --upgrade` verifica la versione corrente, scarica l'archivio
più recente dal server, verifica il SHA256 e lo sostituisce.

## Quick Start

```bash
# Avvia la TUI interattiva
mmcode

# Modalità headless (singolo task)
mmcode --headless --prompt "explain this codebase"

# Diagnostica
mmcode doctor
mmcode provider
```

I provider LLM sono configurati in `~/.mmcode/config.toml` o via
variabili d'ambiente (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, ecc.).

## Feature principali

- **TUI interattiva** con chat, approvazione tool, temi (6), 40+ slash commands
- **Modalità headless** per pipe e integrazione CI
- **17 tool builtin**: file I/O, bash, grep, glob, web, fetch, media
- **Modalità agentiche**: plan, goal, subagent (paralleli), swarm, cron, background
- **Provider**: OpenAI, Anthropic, Google, Ollama, LM Studio, OpenRouter e altri
- **MCP client** (stdio, HTTP, SSE)
- **Memoria persistente dei progetti** (`.mmcode/context.md` + `AGENTS.md`)
- **Compaction automatica** del contesto (soglia 80%)
- **Aggiornamento in-place** via `--upgrade` (binari serviti da Route60)

## Licenza

MIT
