# Decyzje projektowe Jarvis

Data bazowa: 25.12.2026. Aktualizować po każdej nowej decyzji.

## Aktualne decyzje — USTALONE
| Obszar | Kierunek | Uwagi |
|---|---|---|
| Fundament | Własny, modułowy Core | Nie tylko nakładka czatu |
| Środowisko | Linux server + desktop | Backend niezależny od UI |
| Autonomia | Półautonomiczna | Wysokie ryzyko wymaga zgody |
| AI | Lokalna jako podstawa | Ollama i llama.cpp |
| Sprzęt | AMD | Model GPU/VRAM nieznany |
| Priorytety | Minimalny koszt, lokalne AI, aplikacja natywna, serwer, współpraca z innymi AI | MVP przed rozbudową |

## Proponowany stos — PROPONOWANE
FastAPI + Python 3.12+, Tauri 2 + Svelte + TypeScript, SQLite na start, Ollama najpierw, llama.cpp po MVP, systemd; Docker/Podman tylko gdy potrzebny sandbox. PostgreSQL/pgvector, Redis, n8n i OpenHands są rozszerzeniami zależnymi od potrzeby.

## Historia kierunku
1. Prototyp phone-first: rozważano Tasker, Termux, Ollama i sandbox/kontenery. Była to koncepcja, nie docelowy host.
2. Etap server/Linux: priorytet przeszedł na serwer Linux/Ubuntu, dostęp lokalny i zdalny, terminal, agenci, automatyzacja, bezpieczeństwo, kodowanie i lokalne AI.
3. Wariant sprzętowy pośredni: dedykowany komputer, 16 GB RAM i Nvidia — historyczny, zastąpiony późniejszym kierunkiem AMD.
4. Aktualny wariant: custom core, server-desktop, semi-autonomous, AMD, Ollama + llama.cpp, minimalny koszt.

## Do potwierdzenia
- dokładny model AMD GPU i VRAM;
- CPU, RAM, płyta główna;
- dystrybucja Linux, wersja, kernel i sterowniki;
- podział ról GitHub/Forgejo;
- rola telefonu: pilot, klient Android czy host narzędzi;
- licencja własnego kodu;
- oficjalne API i bezpieczeństwo Muse.ai.

Nie kasować historii. Nowa decyzja oznacza zmianę statusu poprzedniej na „zastąpiona”, z datą i przyczyną. Pytanie lub rekomendacja AI nie jest decyzją użytkownika.
