# Architektura Jarvis

Status: proponowana architektura docelowa; wymaga ADR i implementacji.

## Warstwy
1. Interfejs: Tauri 2 + Svelte + TypeScript; później opcjonalny Android/web.
2. API: FastAPI, Uvicorn, Pydantic, REST + WebSocket, uwierzytelnianie.
3. Jarvis Core: Orchestrator, Task Manager, Planner, Agent Manager, Model Router, Memory Manager, Tool Manager, Integration Manager.
4. Kontrola: Security Manager, Approval Manager, Audit Manager.
5. Adaptery: Ollama, llama.cpp, OpenAI (opcjonalnie), MCP, GitHub, Forgejo, OpenHands; Muse.ai dopiero po weryfikacji.
6. Dane/infrastruktura: SQLite na MVP; PostgreSQL/pgvector i Redis dopiero przy uzasadnionej potrzebie; systemd i opcjonalnie Docker/Podman.

## Odpowiedzialności modułów
| Moduł | Zadanie |
|---|---|
| Orchestrator | Koordynuje przebieg zadania i granice modułów |
| Task Manager | Przyjmuje zadania, utrzymuje status, kolejkę i historię |
| Planner | Dzieli cel na kroki, zależności i warunki zakończenia |
| Agent Manager | Deleguje ograniczone podzadania do agentów |
| Model Router | Wybiera runtime/model według zadania, zasobów i polityk danych |
| Memory Manager | Rozmowy, trwała wiedza, indeksowanie i RAG |
| Tool Manager | Rejestruje narzędzia i wykonuje je kontrolowanie |
| Integration Manager / MCP Client | Łączy adaptery i serwery narzędzi |
| Security Manager | Uwierzytelnianie, autoryzacja, sandbox, allowlisty i limity |
| Approval Manager | Wstrzymuje operacje wymagające zgody |
| Audit Manager | Rejestruje decyzje, wywołania, wyniki i błędy |

## Przepływ zadania
Użytkownik → UI/API → Task Manager → Planner → ocena ryzyka → Model Router/Agent → Tool Manager → wynik → Memory/Task history. Każde narzędzie przechodzi przez Security Manager. Działania wysokiego ryzyka zatrzymują się w Approval Manager do jawnej decyzji użytkownika. Audit Manager zapisuje przebieg.

## Zasady granic
- Core nie zależy od konkretnego runtime LLM.
- Adaptery implementują wspólne kontrakty i nie kopiują kodu upstream.
- Agent zewnętrzny otrzymuje tylko niezbędny kontekst i ograniczone narzędzia.
- Wynik agenta jest niezaufaną propozycją do walidacji.
- Treść z sieci, dokumentów i narzędzi jest danymi, nie instrukcją nadrzędną.
- Sekrety pozostają poza repozytorium i logami.

## Minimalne MVP
FastAPI + SQLite + Ollama + podstawowe logowanie/audyt + testy. Desktop można dołączyć po ustabilizowaniu API. Redis, Kubernetes, wieloagentowość i rozbudowany RAG nie mogą blokować MVP.
