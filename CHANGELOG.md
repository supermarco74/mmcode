# Changelog

## 0.8.10 — 2026-12-19

- Rimossa la lettera Braille (spinner animato) dalla riga di fase dell'attività:
  il fulmine (⚡) ora appare senza il Braille sovrapposto.

## 0.8.9 — 2026-12-19

- Rimozione del pairing/login Route60: i modelli sono ora forniti direttamente
  da Route60 tramite API key come Bearer token, senza flusso di abbinamento.
- Manutenzione procedure di aggiornamento (`--upgrade`): `check_for_update`,
  `run_upgrade`, verifica SHA256.

## 0.8.8 e precedenti

- Port Rust di kimi-code: TUI, agent loop, tool, MCP, compaction, memoria
  persistente dei progetti.
- Binari distribuiti da [route60.easytaskflow.app](https://route60.easytaskflow.app).
