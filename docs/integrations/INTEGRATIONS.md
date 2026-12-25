# Integracje Jarvis

Planowane nie oznacza zainstalowane ani działające. Każda integracja wymaga określenia celu, API, uwierzytelnienia, uprawnień, limitów, kosztów, ryzyk, testu i alternatywy.

| Integracja | Rola | Status / zasada |
|---|---|---|
| Ollama | Lokalny runtime LLM | Pierwszy runtime MVP |
| llama.cpp | Alternatywny runtime | Drugi runtime; osobny upstream build |
| OpenAI API | Zewnętrzny model/delegat | Opcjonalny; kontrola danych i kosztów |
| MCP | Standaryzowany interfejs narzędzi | Planowany; tylko zaufane serwery |
| GitHub | Hosting kodu, issue, CI | Repo Wiedza jest bazą dokumentacji, nie kodem Jarvis |
| Forgejo | Self-hosted Git, issue/PR, webhooki | Planowana integracja; nie wymaga MVP |
| OpenHands | Agent programistyczny | Opcjonalny, izolowany wykonawca |
| n8n | Automatyzacja workflow | Później, gdy Task Manager nie wystarczy |
| Playwright | Automatyzacja przeglądarki/testy | Sandbox i zatwierdzanie akcji |
| Muse.ai | Potencjalna współpraca | Niezweryfikowane; najpierw oficjalne API i model bezpieczeństwa |

## Reguły
1. Adaptery oddzielają Core od zewnętrznych API.
2. Tokeny mają minimalne uprawnienia i nie trafiają do repo ani logów.
3. Agent dostaje ograniczony kontekst i jawnie przekazane narzędzia.
4. Wyniki narzędzi i agentów są niezaufanymi danymi.
5. Operacje zapisujące, publikujące, usuwające lub ujawniające dane przechodzą przez politykę ryzyka.
6. Preferować utrzymywane implementacje; nie zakładać, że przykładowy serwer MCP z archiwalnego repo jest produkcyjny.

## OpenHands
Może wykonywać zadania kodowe w izolowanym środowisku. Jarvis Core pozostaje właścicielem planowania, zadań, uprawnień, zatwierdzeń, pamięci i audytu.

## Muse.ai
Nie przyznawać dostępu do lokalnego systemu na podstawie samego zaproszenia lub rozmowy. Najpierw potwierdzić oficjalne API, autoryzację, webhooki, uprawnienia i możliwość ograniczenia operacji.
