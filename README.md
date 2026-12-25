# JARVIS — centralna baza wiedzy

To repozytorium jest punktem odniesienia dla planowania, projektowania i dalszej budowy Jarvis.

## Zacznij tutaj
1. [Master Project Brief](docs/JARVIS_PROJECT_MASTER_BRIEF_PL.md) — pełny dokument przekazania kontekstu.
2. [Architektura](docs/architecture/ARCHITECTURE.md) — warstwy, moduły i przepływ zadań.
3. [Decyzje projektowe](docs/decisions/DECISIONS.md) — aktualne wybory i historia zmian.
4. [Roadmapa](roadmap/ROADMAP.md) — fazy i backlog JARVIS-001–026.
5. [Integracje](docs/integrations/INTEGRATIONS.md) — modele, MCP, GitHub, Forgejo i agenci.
6. [Bezpieczeństwo](docs/security/SECURITY.md) — półautonomia, ryzyko, zgody i audyt.
7. [Changelog](CHANGELOG.md) — historia aktualizacji bazy.

## Aktualny kierunek
- Własny, modułowy Jarvis Core.
- Linux server + desktop.
- Półautonomia; działania wysokiego ryzyka wymagają jawnej zgody.
- Lokalna AI: Ollama + llama.cpp, wspólny Model Router.
- Sprzęt docelowy AMD; dokładny model GPU/VRAM, CPU, RAM i dystrybucja Linux wymagają potwierdzenia.
- Minimalny koszt i małe MVP przed rozbudową infrastruktury.
- Proponowany stos: FastAPI, SQLite na start, Tauri 2 + Svelte + TypeScript.
- Integracje z innymi AI i usługami przez kontrolowane adaptery/API/MCP.

## Status informacji
- **USTALONE** — decyzja użytkownika.
- **PROPONOWANE** — rekomendacja do zatwierdzenia.
- **DO POTWIERDZENIA** — brak danych lub testu.
- **ZAPLANOWANE** — nie oznacza wykonania.
- **WYKONANE** — tylko po potwierdzeniu commitem, testem lub działającą instalacją.

Nie przechowuj tu haseł, tokenów, kluczy API ani prywatnych danych. Repozytorium Wiedza jest bazą dokumentacji, nie repozytorium kodu aplikacji Jarvis.
