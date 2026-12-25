# Roadmapa Jarvis

Status: plan. Zadania poniżej nie oznaczają utworzonych GitHub Issues ani wykonanej pracy.

## Faza 0 — Fundament
- [ ] JARVIS-001 — Architecture and ADR: zatwierdzić architekturę i decyzje.
- [ ] JARVIS-002 — Monorepo bootstrap: struktura, Python/Node/Rust, README.
- [ ] JARVIS-003 — CI quality gates: testy, lint, type-check, skan sekretów.
- [ ] Potwierdzić OS, CPU, RAM, GPU AMD, VRAM, kernel i sterowniki.
- [ ] Ustalić hosting kodu i licencję.

## Faza 1 — Serwer i MVP
- [ ] JARVIS-004 — FastAPI backend: konfiguracja, health, API versioning, logowanie.
- [ ] JARVIS-005 — Lifecycle/systemd: uruchamianie, restart, logi.
- [ ] JARVIS-006 — Common LLM interface: streaming, timeout, health check, anulowanie.
- [ ] JARVIS-007 — Ollama adapter.
- [ ] SQLite: zapis rozmów, zadań i audytu.
- [ ] Minimalny Task Manager i endpoint czatu.
Kryterium: wiadomość przechodzi przez API do lokalnego modelu, wynik jest zapisany, testy przechodzą.

## Faza 2 — llama.cpp i AMD
- [ ] JARVIS-008 — llama.cpp adapter i osobny build upstream.
- [ ] JARVIS-009 — AMD capability detector i Model Router.
- [ ] Najpierw CPU build kontrolny, potem ROCm/HIP lub Vulkan dla konkretnego GPU.
Kryterium: oba runtime działają przez wspólny kontrakt.

## Faza 3 — Desktop
- [ ] JARVIS-010 — Tauri desktop MVP: czat, konfiguracja serwera, status, historia.
- [ ] JARVIS-011 — Device pairing i API security: tokeny, TLS dla dostępu zdalnego.

## Faza 4 — Pamięć
- [ ] JARVIS-012 — Conversation/long-term memory: zapis, eksport, kontrola i usuwanie.
- [ ] JARVIS-013 — Local RAG: import, chunking, embeddingi, cytowane wyniki.

## Faza 5 — Autonomia i integracje
- [ ] JARVIS-014 — Agent Orchestrator.
- [ ] JARVIS-015 — Approval workflow.
- [ ] JARVIS-016 — MCP client.
- [ ] JARVIS-017 — External AI and agent delegation.
- [ ] Adapter GitHub/Forgejo z minimalnymi uprawnieniami.

## Faza 6 — Narzędzia i hardening
- [ ] JARVIS-018 — Sandboxed Tool Manager: terminal, pliki, procesy.
- [ ] JARVIS-019 — Audit, diagnostics and backup.
- [ ] Testy bezpieczeństwa, prompt injection, autoryzacji i backupu.

## Późniejsze rozszerzenia P2/P3
- [ ] JARVIS-020 — Voice input/output.
- [ ] JARVIS-021 — Android client / kanał mobilny.
- [ ] JARVIS-022 — Multi-agent collaboration.
- [ ] JARVIS-023 — Scheduler and automations.
- [ ] JARVIS-024 — Self-maintenance z approval gate.
- [ ] JARVIS-025 — Observability i dashboard.
- [ ] JARVIS-026 — PostgreSQL/pgvector migration.

Zasada: najpierw działające pionowe MVP. Redis, Kubernetes, osobna vector DB, n8n i OpenHands nie są warunkiem startu. Status zmieniać na podstawie commita i testów.
