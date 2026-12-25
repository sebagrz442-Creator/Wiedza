# JARVIS — MASTER PROJECT BRIEF

**Wersja dokumentu:** 1.0  
**Data aktualizacji:** 25 grudnia 2026  
**Język:** polski  
**Cel:** kompletny dokument przekazania kontekstu innemu AI lub programiście, bez mylenia decyzji projektowych z pracami już wykonanymi.

---

## 0. Instrukcja dla kolejnego AI

Traktuj ten dokument jako główne źródło kontekstu projektu Jarvis. Kontynuuj projekt zgodnie z poniższymi decyzjami, ale nie zakładaj, że zaplanowane elementy zostały już zainstalowane, uruchomione, skompilowane lub opublikowane.

Najważniejsze zasady:

1. Jarvis ma być własnym, modułowym systemem AI działającym przede wszystkim lokalnie na serwerze/komputerze użytkownika.
2. Aktualny kierunek to **custom core, server + desktop, dwa możliwe silniki LLM (Ollama i llama.cpp), półautonomia i sprzęt AMD**.
3. Priorytety: niski koszt, lokalne AI, natywna aplikacja, serwer, współpraca z innymi AI.
4. Bezpieczeństwo ma być częścią architektury od początku. Działania wysokiego ryzyka wymagają jawnego zatwierdzenia użytkownika.
5. Najpierw należy uruchomić małe MVP. Nie wdrażać od razu Kubernetes, Redis, Qdrant ani rozbudowanej infrastruktury, jeśli nie ma realnej potrzeby.
6. Każde AI pracujące nad projektem musi odróżniać: **ustalone**, **proponowane**, **do sprawdzenia**, **wykonane** i **zablokowane**.
7. Nie twierdzić, że istnieje repozytorium Jarvis, działający serwer, zainstalowany model, skompilowany backend AMD lub gotowa aplikacja desktopowa, dopóki nie ma na to dowodu.

---

## 1. Wizja i cel produktu

Jarvis ma być lokalnym, rozszerzalnym asystentem/agentem AI, który łączy rozmowę, planowanie, pamięć, wykonywanie narzędzi, automatyzację i współpracę z innymi modelami lub agentami.

Docelowo system powinien:

- przyjmować polecenia użytkownika przez aplikację desktopową, a później opcjonalnie przez Androida i interfejs sieciowy;
- rozumieć zadanie, dzielić je na kroki i planować ich kolejność;
- wybierać odpowiedni model AI i kierować do niego zadania;
- korzystać z lokalnych modeli, a opcjonalnie z usług chmurowych;
- utrzymywać pamięć rozmów, preferencji projektowych i wiedzy, z możliwością kontroli oraz usuwania danych;
- uruchamiać narzędzia i agentów w kontrolowanym środowisku;
- łączyć się z repozytoriami, usługami, API oraz innymi AI;
- rejestrować wykonane czynności i uzasadniać, jakie działania zostały podjęte;
- działać jako usługa serwerowa niezależnie od tego, czy aplikacja desktopowa jest otwarta.

Jarvis nie ma być wyłącznie nakładką czatu na jeden model. Ma być warstwą orkiestracji nad modelami, pamięcią, narzędziami, agentami i usługami.

## 2. Ewolucja planu i aktualny kierunek

### 2.1. Wcześniejszy etap — prototyp mobilny

Pierwszy kierunek zakładał rozpoczęcie od telefonu, a następnie przeniesienie rozwiązania na komputer/serwer. Wśród rozważanych narzędzi znalazły się Termux, Tasker, Ollama oraz środowiska kontenerowe/sandbox. Ten etap był koncepcją prototypową, a nie potwierdzoną docelową architekturą.

### 2.2. Etap serwerowy

Następnie priorytet przesunął się na własny serwer Linux/Ubuntu, dostęp lokalny i zdalny, wysoką autonomię oraz moduły terminala, agentów, automatyzacji, bezpieczeństwa, kodowania i lokalnego AI. Rozważano też Forgejo jako element zarządzania kodem.

### 2.3. Decyzje sprzętowe pośrednie

W jednym z etapów rozważano dedykowany komputer, 16 GB RAM i kartę Nvidia. To była wcześniejsza konfiguracja rozważana dla prototypu; nie jest ona aktualną decyzją sprzętową.

### 2.4. Najnowsza decyzja architektoniczna

Najnowszy zestaw decyzji, który należy przyjąć jako obowiązujący plan, jest następujący:

| Obszar | Aktualna decyzja |
|---|---|
| Fundament | Własna architektura / custom core |
| Silniki AI | Oba: Ollama oraz llama.cpp |
| Autonomia | Półautonomiczna (semi-autonomous) |
| Środowisko | Server + desktop |
| Sprzęt docelowy | AMD GPU |
| Priorytet kosztowy | Minimalny koszt |
| AI | Lokalny model jako podstawa; chmura i inne AI jako opcjonalne rozszerzenia |
| Produkt | Natywna aplikacja + działający niezależnie backend serwerowy |
| Integracje | Współpraca z innymi AI, agentami i usługami |

**Ważne:** dokładny model procesora, GPU AMD, ilość pamięci VRAM, RAM, dystrybucja systemu i wersja sterowników nie są potwierdzone. Nie dobierać ostatecznej ścieżki ROCm/HIP bez tych informacji.

### 2.5. Android, Termux i Shizuku

W późniejszej rozmowie pojawił się wątek Termux oraz prawdopodobnie Shizuku (nazwa wymaga potwierdzenia). Nie ma wystarczająco jednoznacznej decyzji, aby uznać je za część rdzenia serwerowego. Traktować je jako możliwy późniejszy kanał integracji z Androidem. Nie zastępować nimi systemu operacyjnego serwera ani środowiska desktopowego bez osobnej decyzji.

---

## 3. Zasady architektury

### 3.1. Architektura warstwowa

```text
                         UŻYTKOWNIK
                              |
                 Aplikacja desktopowa / API
                              |
                    JARVIS CORE / API
                              |
     +------------------------+-------------------------+
     |                        |                         |
 Task Manager             Planner                 Agent Manager
     |                        |                         |
     +------------------------+-------------------------+
                              |
     +------------------------+-------------------------+
     |                        |                         |
 Memory Manager          Model Router             Tool Manager
     |                        |                         |
     +------------------------+-------------------------+
                              |
                  Security / Approval Layer
                              |
                       Audit Manager
                              |
          +-------------------+--------------------+
          |                   |                    |
       LLM Engines         Integrations         Storage
          |                   |                    |
     +----+----+        +-----+------+       +-----+------+
     |         |        |            |       |            |
  Ollama   llama.cpp  MCP/API     Forgejo   SQLite    PostgreSQL
     |         |        |            |       (+vector)   (later)
 Local models  Local   OpenAI/     OpenHands  Redis     (later)
               models  ChatGPT     (optional) (later)
                       Muse.ai
                       (planned,
                       unverified)
```

Schemat jest logiczny, a nie gotowym diagramem wdrożeniowym. Moduły mogą początkowo działać jako pakiety w jednym procesie backendowym; nie ma potrzeby dzielić ich od razu na mikroserwisy.

### 3.2. Główne moduły Jarvis Core

| Moduł | Odpowiedzialność | Minimalna wersja MVP |
|---|---|---|
| Task Manager | Przyjmowanie zadań, status, kolejka i historia wykonania | Tak |
| Planner | Rozbijanie zadań na kroki i zależności | Prosta wersja |
| Agent Manager | Tworzenie/koordynacja agentów, delegowanie zadań | Później, po MVP |
| Memory Manager | Pamięć rozmów, metadane, wyszukiwanie i RAG | Pamięć rozmów w MVP |
| Model Router | Wybór Ollama/llama.cpp/usługi zewnętrznej | Tak |
| Tool Manager | Rejestr i kontrolowane uruchamianie narzędzi | Minimalny zestaw |
| Security Manager | Uwierzytelnienie, uprawnienia, sandbox, zgody | Tak, od początku |
| Approval Manager | Wstrzymywanie działań ryzykownych do czasu akceptacji | Tak, od początku |
| Audit Manager | Rejestrowanie poleceń, wywołań narzędzi i decyzji | Tak, od początku |
| Integration Manager | Adaptery do API, MCP, repozytoriów i innych AI | Interfejs + pierwsze adaptery |

### 3.3. Przepływ przykładowego zadania

1. Użytkownik wysyła polecenie przez aplikację.
2. API uwierzytelnia użytkownika i tworzy rekord zadania.
3. Planner określa plan oraz wymagane narzędzia.
4. Security Manager klasyfikuje ryzyko.
5. Model Router wybiera lokalny lub zewnętrzny model.
6. Agent/Task Manager wykonuje kolejne kroki.
7. Każde użycie narzędzia przechodzi przez Tool Manager.
8. Działanie wymagające zgody jest wstrzymywane, a użytkownik dostaje podgląd i przyciski akceptacji/odrzucenia.
9. Wynik trafia do pamięci i historii zadania.
10. Audit Manager zapisuje przebieg, wynik i ewentualne błędy.

---

## 4. Proponowany stos technologiczny

To rekomendowany stos dla aktualnego kierunku, a nie lista już zainstalowanych programów.

| Warstwa | Technologia | Rola |
|---|---|---|
| Backend/API | Python 3.12+ i FastAPI | API, logika biznesowa i orkiestracja |
| Serwer HTTP | Uvicorn | Uruchamianie FastAPI |
| Walidacja | Pydantic | Schematy wejścia/wyjścia i konfiguracja |
| Desktop | Tauri 2 + Svelte + TypeScript + Vite | Natywna aplikacja, mniejszy narzut niż typowy Electron |
| Komunikacja | HTTPS REST + WebSocket | API i zdarzenia/statusy na żywo |
| Silnik lokalny 1 | Ollama | Łatwy w obsłudze runtime dla modeli lokalnych |
| Silnik lokalny 2 | llama.cpp | Alternatywny, bardziej bezpośrednio konfigurowalny runtime |
| Interfejs modeli | Własny wspólny adapter LLM | Uniezależnienie Core od konkretnego runtime |
| Integracje narzędzi | MCP (Model Context Protocol) | Standaryzowane połączenia z narzędziami i serwerami MCP |
| Baza MVP | SQLite | Minimalne wymagania operacyjne |
| Baza docelowa | PostgreSQL + pgvector (opcjonalnie) | Wiele użytkowników, większa skala i wyszukiwanie wektorowe |
| Kontenery | Docker Compose | Powtarzalne środowisko usług, gdy będzie potrzebne |
| Testy backendu | pytest | Testy jednostkowe/integracyjne |
| Jakość Python | Ruff + mypy lub pyright | Formatowanie, lint i analiza typów |
| Testy UI | Vitest + Playwright | Testy frontendu i scenariuszy UI |
| CI | GitHub Actions | Automatyczne testy i kontrola jakości |
| Usługa Linux | systemd | Uruchamianie backendu przy starcie systemu |

### Dlaczego ten wybór

- FastAPI jest szybkim sposobem na zbudowanie lokalnego API i asynchronicznych endpointów.
- Tauri 2 pozwala tworzyć aplikację desktopową z webowym frontendem i natywną warstwą Rust.
- Svelte ogranicza złożoność UI dla niewielkiego zespołu/projektu.
- SQLite pozwala uruchomić MVP bez oddzielnego serwera bazy danych.
- Adaptery pozwolą wymienić model, runtime lub usługę zewnętrzną bez przepisywania całego Jarvis Core.

---

## 5. Silniki AI i obsługa AMD

### 5.1. Ollama

Rola: pierwszy, domyślny runtime lokalnych modeli. Jarvis komunikuje się z nim przez lokalne HTTP API. Ollama ma skrócić czas potrzebny do uruchomienia pierwszej działającej wersji.

### 5.2. llama.cpp

Rola: drugi, niezależny runtime, który daje dodatkową kontrolę nad uruchamianiem modeli i konfiguracją backendu. Repozytorium źródłowe należy pobrać osobno z:

- https://github.com/ggml-org/llama.cpp

Nie kopiować całego kodu llama.cpp do repozytorium Jarvis. Traktować go jako osobny projekt upstream, osobny build i osobny adapter integracyjny. W repo Jarvis przechowywać konfigurację, skrypt instalacyjny/build i dokumentację integracji, nie duplikat źródeł.

### 5.3. Model Router

Wspólny interfejs powinien obsługiwać co najmniej:

- `chat` / generowanie odpowiedzi;
- streaming tokenów;
- limity kontekstu i informacje o modelu;
- health check runtime;
- timeouty i anulowanie;
- wybór modelu według typu zadania, dostępnej pamięci i możliwości sprzętu;
- fallback na CPU lub alternatywny runtime;
- kontrolę, czy zadanie może wysłać dane poza urządzenie.

Nie zakładać, że oba silniki muszą jednocześnie ładować modele do VRAM. Router może przełączać backend zależnie od zadania i dostępnych zasobów.

### 5.4. AMD: decyzje przed kompilacją

Ścieżka przyspieszenia zależy od konkretnego modelu GPU, systemu operacyjnego, wersji kernela, sterowników i dostępnego backendu. Możliwe kierunki:

- **ROCm/HIP** — preferowany, jeśli dana karta i system są wspierane przez aktualny stos ROCm;
- **Vulkan** — alternatywa do sprawdzenia, jeśli ścieżka ROCm nie jest odpowiednia;
- **CPU** — obowiązkowy fallback i najłatwiejszy build kontrolny.

Nie obiecywać działania ROCm na każdej karcie AMD. Przed instalacją zebrać: dokładny model GPU, VRAM, model CPU, RAM, dystrybucję i wersję Linux, kernel oraz wersję sterownika.

### 5.5. Przykładowe komendy build llama.cpp na serwerze Linux

**CPU-only (build kontrolny):**

```bash
sudo apt update
sudo apt install -y git build-essential cmake ninja-build

git clone --depth 1 https://github.com/ggml-org/llama.cpp.git
cd llama.cpp
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DGGML_NATIVE=OFF
cmake --build build --config Release -j2
```

**ROCm/HIP (wyłącznie po potwierdzeniu zgodności GPU/OS i instalacji ROCm):**

```bash
sudo apt install -y git build-essential cmake ninja-build
# ROCm/HIP musi być wcześniej zainstalowany zgodnie z oficjalną instrukcją AMD.
git clone --depth 1 https://github.com/ggml-org/llama.cpp.git
cd llama.cpp
cmake -S . -B build-hip -DCMAKE_BUILD_TYPE=Release -DGGML_HIP=ON
cmake --build build-hip --config Release -j2
```

**Vulkan (po instalacji odpowiedniego SDK/sterownika):**

```bash
sudo apt install -y git build-essential cmake ninja-build libvulkan-dev
# Instalacja Vulkan SDK/sterownika zależy od dystrybucji i GPU.
git clone --depth 1 https://github.com/ggml-org/llama.cpp.git
cd llama.cpp
cmake -S . -B build-vulkan -DCMAKE_BUILD_TYPE=Release -DGGML_VULKAN=1
cmake --build build-vulkan --config Release -j2
```

Nazwy opcji CMake i wymagania backendów należy sprawdzić w aktualnym README/CMakeLists upstream przed uruchomieniem, ponieważ projekt może zmienić flagi między wersjami. Budować na docelowym serwerze lub maszynie zgodnej z docelowym GPU. Nie traktować builda CPU jako potwierdzenia akceleracji AMD.

---

## 6. Programy i pakiety do inicjalizacji

Poniższy spis jest planem instalacyjnym. **Nie oznacza, że programy są już zainstalowane.** Pakiety instalować etapami, nie wszystkimi naraz.

### 6.1. Fundament systemowy

| Program | Priorytet | Kiedy | Zastosowanie |
|---|---|---|---|
| Git | P0 | Pierwszy etap | Kontrola wersji |
| GitHub CLI (`gh`) | P1 | Po skonfigurowaniu konta | Praca z repozytoriami i issue z terminala |
| Python 3.12+ | P0 | Pierwszy etap | Backend i logika AI |
| `uv` | P0 | Pierwszy etap | Środowiska i zależności Python |
| Node.js LTS | P0 | Pierwszy etap desktop | Narzędzia frontendu |
| pnpm | P0 | Pierwszy etap desktop | Menedżer pakietów JS |
| Rust stable | P1 | Etap desktop | Warstwa natywna Tauri |
| CMake | P1 | Etap llama.cpp | Konfiguracja kompilacji |
| GCC/Clang + build-essential | P1 | Etap llama.cpp | Kompilator C/C++ |
| Ninja | P2 | Opcjonalnie | Szybszy system build |
| `curl`, `jq` | P1 | Pierwszy etap | Diagnostyka API i skrypty |

### 6.2. Backend Jarvis

| Pakiet | Priorytet | Zastosowanie |
|---|---|---|
| FastAPI | P0 | API backendu |
| Uvicorn | P0 | Serwer ASGI |
| Pydantic | P0 | Walidacja danych |
| SQLAlchemy albo SQLModel | P1 | Dostęp do bazy; wybrać jeden |
| Alembic | P1 | Migracje schematu bazy |
| pytest | P0 | Testy backendu |
| Ruff | P0 | Lint i formatowanie Python |
| mypy albo pyright | P1 | Analiza typów |

### 6.3. AI i modele

| Program | Priorytet | Zastosowanie |
|---|---|---|
| Ollama | P0 | Pierwszy runtime lokalny |
| llama.cpp | P1 | Drugi runtime; osobny build |
| ROCm/HIP | P1 warunkowo | AMD GPU, tylko gdy wspierane |
| Vulkan runtime/SDK | P2 warunkowo | Alternatywna ścieżka GPU |
| `rocminfo` | P1 warunkowo | Weryfikacja środowiska ROCm |
| `clinfo` | P2 | Diagnostyka OpenCL, jeśli potrzebna |
| `radeontop` | P2 | Monitorowanie aktywności GPU, zależnie od karty |
| LiteLLM | P2 | Opcjonalny routing/proxy dla wielu API |

### 6.4. Desktop

| Program | Priorytet | Zastosowanie |
|---|---|---|
| Tauri 2 CLI | P1 | Budowanie aplikacji natywnej |
| Svelte | P1 | Interfejs użytkownika |
| TypeScript | P1 | Typowanie frontendu |
| Vite | P1 | Dev server i bundling |
| Vitest | P2 | Testy komponentów/logiki UI |
| Playwright | P2 | Testy end-to-end |

### 6.5. Integracje, automatyzacja i agenci

| Program/usługa | Status w planie | Rola |
|---|---|---|
| MCP SDK / MCP servers | Planowane | Standaryzowane narzędzia i integracje |
| Forgejo | Planowana integracja | Samodzielnie hostowany Git service; repozytoria, webhooki, issue/PR workflow |
| GitHub | Planowana integracja | Repozytorium projektu i CI, jeżeli wybrany hosting to GitHub |
| OpenHands | Opcjonalny | Zewnętrzny agent programistyczny; uruchamiać odseparowanie od Core |
| n8n | Opcjonalny | Automatyzacje workflow, dopiero gdy własny Task Manager nie wystarczy |
| Playwright | Planowany | Automatyzacja przeglądarki/testy, z kontrolą uprawnień |
| OpenAI/ChatGPT API | Opcjonalne | Zewnętrzny model/agent i fallback; nie jest wymagany do działania lokalnego |
| Muse.ai | Planowana, niezweryfikowana | Integracja do zbadania; nie zakładać dostępności API ani możliwości delegowania poleceń bez weryfikacji |

### 6.6. Bazy i infrastruktura

| Program | Priorytet | Zastosowanie |
|---|---|---|
| SQLite | P0 | Baza MVP |
| PostgreSQL | P2 | Migracja przy wzroście potrzeb |
| pgvector | P2 | Wektory/RAG w PostgreSQL, tylko gdy potrzebne |
| Redis | P3 | Cache/kolejki/współdzielony stan przy realnej potrzebie |
| Docker Engine + Compose | P1 | Powtarzalne środowisko i izolacja usług |
| Podman rootless | Alternatywa | Kontenery rootless/sandbox |
| systemd | P1 | Uruchamianie backendu jako usługi |
| Restic | P2 | Backup zaszyfrowany |
| Trivy | P2 | Skanowanie obrazów/dependencies |
| Gitleaks | P1 | Wykrywanie sekretów w repo |
| `pip-audit` | P2 | Audyt zależności Python |
| `cargo audit` | P2 | Audyt zależności Rust |

### 6.7. Co uruchomić w pierwszym MVP — minimalny zestaw

1. Linux na serwerze/komputerze.
2. Git.
3. Python + `uv`.
4. FastAPI + Uvicorn + Pydantic.
5. SQLite.
6. Ollama + jeden model dobrany do dostępnej pamięci.
7. Podstawowe logowanie, autoryzacja i audit log.
8. Tauri + Svelte desktop (może być wdrażany zaraz po działającym API).
9. Testy: pytest i Ruff.

`llama.cpp`, PostgreSQL, pgvector, Redis, n8n, OpenHands, wieloagentowość i zaawansowany RAG nie powinny opóźniać pierwszego działającego MVP.

---

## 7. Pamięć i wiedza

### 7.1. Etap 1 — SQLite

Przechowywać co najmniej:

- użytkowników/urządzenia i sesje;
- rozmowy oraz wiadomości;
- zadania i ich statusy;
- plany i kroki zadań;
- rejestr narzędzi i wywołań;
- zgody/odmowy;
- wpisy audytowe;
- metadane dokumentów.

### 7.2. Etap 2 — lokalny RAG

Po uruchomieniu MVP dodać:

- ingest dokumentów;
- ekstrakcję tekstu i metadanych;
- indeksowanie fragmentów;
- embeddingi lokalne;
- wyszukiwanie semantyczne;
- cytowanie źródła i lokalizacji fragmentu;
- usuwanie/odświeżanie indeksu po zmianie dokumentu.

### 7.3. Etap 3 — PostgreSQL + pgvector

Migracja dopiero, gdy SQLite przestanie wystarczać ze względu na współbieżność, skalę, backup lub wymagania wektorowe. Nie stawiać PostgreSQL i Redis automatycznie „na zapas”.

---

## 8. Półautonomia i model bezpieczeństwa

Jarvis ma działać półautonomicznie. Użytkownik nie powinien zatwierdzać każdego bezpiecznego kroku, ale działania nieodwracalne, uprzywilejowane lub ujawniające dane muszą przejść przez approval workflow.

### 8.1. Przykładowe klasy ryzyka

| Klasa | Przykłady | Zasada |
|---|---|---|
| Niskie | Odczyt dozwolonego pliku, wyszukanie dokumentacji, podsumowanie | Możliwe automatyczne wykonanie w granicach uprawnień |
| Średnie | Zapis nowego pliku w katalogu roboczym, uruchomienie testów, zmiana pliku projektu | Ograniczony sandbox, log i możliwość cofnięcia |
| Wysokie | Usuwanie danych, instalacja programów, zmiana konfiguracji systemu, uruchomienie nieznanego skryptu, publikacja kodu, wysyłka prywatnych danych, operacje na kontach/płatnościach | Jawna zgoda użytkownika przed wykonaniem |

### 8.2. Wymagane zabezpieczenia

- domyślna zasada najmniejszych uprawnień;
- allowlist narzędzi, katalogów, hostów i komend;
- sandbox dla terminala, kodu i przeglądarki;
- limity czasu, CPU, RAM, rozmiaru plików i liczby wywołań;
- blokowanie lub wymaganie potwierdzenia dla działań uprzywilejowanych;
- podgląd dokładnej operacji przed akceptacją;
- możliwość anulowania zadania;
- audyt: kto/co/kiedy/jakie narzędzie/jaki wynik;
- bezpieczne przechowywanie sekretów w systemowym magazynie lub zmiennych środowiskowych, nie w repo;
- ochrona przed prompt injection w dokumentach, stronach i wynikach narzędzi;
- rozdzielenie instrukcji systemowych od niezaufanych danych pobranych z sieci;
- kopie zapasowe przed operacjami destrukcyjnymi.

### 8.3. Zasada dla agentów zewnętrznych

Żaden agent zewnętrzny (OpenHands, model chmurowy, przyszłe Muse.ai lub inna usługa) nie może samodzielnie uzyskać nieograniczonego dostępu do systemu. Dostaje wąski zakres zadania i jawnie przekazane narzędzia. Wynik agenta jest traktowany jako niezaufana propozycja do walidacji przez Jarvis Core.

---

## 9. Integracje i ich status

### 9.1. Forgejo

Cel: samodzielnie hostowana usługa Git do zarządzania kodem, repozytoriami, issue, pull requestami i webhookami. Rozważyć jako alternatywę lub uzupełnienie GitHub. Integracja Jarvis powinna używać tokenu o minimalnych uprawnieniach oraz webhooków/API. Forgejo nie musi być zainstalowane w pierwszym MVP.

Repo: https://codeberg.org/forgejo/forgejo

### 9.2. GitHub

Cel: hosting repozytorium Jarvis, zarządzanie zadaniami i CI. W chwili sporządzania dokumentu konto GitHub jest połączone z integracją, ale dostępne operacje nie obejmują utworzenia nowego repozytorium. Lista widocznych repozytoriów nie zawierała repozytorium o nazwie Jarvis. Nie oznacza to, że nie może istnieć poza zakresem widoczności integracji.

Właściciel widoczny w połączonej integracji: `sebagrz442-Creator`. Proponowany slug nowego repo: `jarvis-core` (propozycja, nie utworzony zasób). Początkowa widoczność: rozważyć Private, dopóki repo nie zostanie oczyszczone z sekretów i prywatnych danych.

### 9.3. OpenAI / ChatGPT

Opcjonalny adapter do zewnętrznego modelu. Nie może być wymagany dla podstawowej funkcjonalności lokalnej. Należy zapewnić kontrolę, które dane mogą opuszczać serwer, limity kosztów i konfigurację modelu.

### 9.4. Muse.ai

Była omawiana możliwość współpracy z Muse.ai. Traktować jako integrację planowaną i niezweryfikowaną. Przed implementacją sprawdzić oficjalne API, model uwierzytelniania, webhooki, warunki użycia i zakres możliwego delegowania. Nie zakładać, że usługa może bezpiecznie wydawać polecenia lokalnemu Jarvisowi.

### 9.5. OpenHands

Opcjonalny agent programistyczny. Może działać jako osobny wykonawca zadań kodowych w odizolowanym środowisku. Nie powinien zastępować Task Managera ani Security Managera Jarvis.

### 9.6. PostgreSQL, Redis i pozostałe usługi

PostgreSQL/pgvector i Redis są rozszerzeniami na późniejszy etap. Ich obecność w schemacie architektury nie oznacza, że są wymagane w MVP.

---

## 10. Struktura monorepo Jarvis

Proponowana struktura głównego repozytorium `jarvis-core`:

```text
jarvis-core/
├── apps/
│   └── desktop/                 # Tauri 2 + Svelte + TypeScript
├── services/
│   └── api/                     # FastAPI, endpointy, auth, WebSocket
├── core/
│   ├── orchestrator/            # Koordynacja przepływów
│   ├── task_manager/            # Zadania, statusy, kolejki
│   ├── planner/                 # Planowanie i zależności
│   ├── agent_manager/            # Agenci i delegowanie
│   ├── model_router/             # Wybór runtime/modelu
│   ├── memory/                  # Pamięć i RAG
│   ├── tools/                   # Rejestr i kontrola narzędzi
│   ├── mcp/                     # Klient MCP
│   ├── approvals/               # Zgody i klasy ryzyka
│   ├── security/                # Polityki, auth, sandbox
│   └── audit/                   # Logi audytowe
├── adapters/
│   ├── ollama/
│   ├── llama_cpp/
│   ├── openai/
│   ├── forgejo/
│   ├── github/
│   └── muse_ai/                 # Dopiero po weryfikacji API
├── infrastructure/
│   ├── docker/
│   ├── systemd/
│   ├── scripts/
│   └── monitoring/
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── docs/
│   ├── architecture/
│   ├── decisions/
│   ├── setup/
│   ├── hardware/
│   └── security/
├── scripts/
├── .github/
│   └── workflows/
├── .env.example
├── .gitignore
├── docker-compose.yml            # Minimalnie; nie wszystkie usługi muszą być aktywne
├── pyproject.toml
├── README.md
└── LICENSE                       # Wybrać świadomie przed publikacją
```

Własny kod Jarvis musi być oddzielony od kodu upstream modeli i agentów. Adaptery powinny opisywać kontrakty, a nie kopiować cudze repozytoria.

---

## 11. Plan prac i GitHub Issues

Poniższe pozycje są proponowanym backlogiem. Nie są potwierdzonymi issue opublikowanymi na GitHub.

### EPIC 0 — Fundament

- **JARVIS-001 — Architecture and ADR**: zaakceptować architekturę, granice modułów, decyzje technologiczne i ADR.
- **JARVIS-002 — Monorepo bootstrap**: utworzyć strukturę katalogów, konfigurację Python/Node/Rust i README.
- **JARVIS-003 — CI quality gates**: workflow testów, lint, type-check i skanowania sekretów.

### EPIC 1 — Serwer

- **JARVIS-004 — FastAPI backend**: aplikacja, konfiguracja, health endpoint, API versioning, logowanie.
- **JARVIS-005 — Server lifecycle / systemd**: konfiguracja procesu, restart, logi, bezpieczne uruchamianie.

### EPIC 2 — AI lokalne i AMD

- **JARVIS-006 — Common LLM interface**: wspólny interfejs dla runtime, streaming, timeout, health check.
- **JARVIS-007 — Ollama adapter**: połączenie z lokalnym Ollama i pierwszy model.
- **JARVIS-008 — llama.cpp adapter and separate build**: skrypt pobrania/build, test CPU, później GPU.
- **JARVIS-009 — AMD capability detector and model router**: wykrywanie zasobów i wybór runtime/backendu.

### EPIC 3 — Desktop

- **JARVIS-010 — Tauri desktop MVP**: okno czatu, konfiguracja serwera, status i historia.
- **JARVIS-011 — Device pairing and API security**: parowanie urządzenia, tokeny, TLS dla połączeń zdalnych.

### EPIC 4 — Pamięć

- **JARVIS-012 — Conversation and long-term memory**: zapis rozmów, ustawienia pamięci, eksport/usuwanie.
- **JARVIS-013 — Local RAG**: import dokumentów, chunking, embeddingi i cytowane wyniki.

### EPIC 5 — Autonomia i integracje

- **JARVIS-014 — Agent Orchestrator**: wykonywanie planu i koordynacja agentów.
- **JARVIS-015 — Approval workflow**: klasy ryzyka, podgląd, akceptacja, odmowa i anulowanie.
- **JARVIS-016 — MCP client**: rejestracja i bezpieczne wywoływanie serwerów MCP.
- **JARVIS-017 — External AI and agent delegation**: delegowanie z ograniczonym kontekstem i walidacja wyników.

### EPIC 6 — Narzędzia i bezpieczeństwo

- **JARVIS-018 — Sandboxed Tool Manager**: terminal, pliki, procesy i narzędzia w kontrolowanym środowisku.
- **JARVIS-019 — Audit, diagnostics and backup**: audyt, diagnostyka, kopie zapasowe i odtwarzanie.

### Backlog późniejszy (P2/P3)

- **JARVIS-020** — Voice input/output.
- **JARVIS-021** — Android client / kanał mobilny.
- **JARVIS-022** — Multi-agent collaboration.
- **JARVIS-023** — Scheduler and automations.
- **JARVIS-024** — Self-maintenance z approval gate.
- **JARVIS-025** — Observability i dashboard.
- **JARVIS-026** — PostgreSQL/pgvector migration.

---

## 12. Kolejność wdrażania

### Faza 0 — Ustalenie sprzętu i repo

- potwierdzić OS i wersję;
- zebrać model GPU AMD, VRAM, CPU, RAM i kernel;
- utworzyć repozytorium `jarvis-core` (obecnie jeszcze nieutworzone);
- dodać README, licencję, `.gitignore`, zasady sekretów i szkielet monorepo.

### Faza 1 — Pierwszy backend

- zainstalować Git, Python, uv;
- utworzyć FastAPI;
- dodać `/health` i podstawowy endpoint czatu;
- połączyć Ollama;
- utworzyć SQLite;
- dodać podstawowe logi i testy.

**Kryterium ukończenia:** użytkownik może wysłać wiadomość do API i dostać odpowiedź lokalnego modelu; zadanie jest zapisane, a testy przechodzą.

### Faza 2 — llama.cpp i sprzęt AMD

- pobrać osobne repo upstream llama.cpp;
- zbudować wersję CPU jako kontrolną;
- sprawdzić AMD ROCm/HIP i Vulkan dla konkretnego modelu GPU;
- zbudować kompatybilny backend;
- dodać adapter i testy Model Router.

**Kryterium ukończenia:** oba runtime odpowiadają przez wspólny interfejs, router wykrywa dostępność i potrafi przełączyć backend.

### Faza 3 — Aplikacja desktopowa

- uruchomić Tauri 2 + Svelte;
- połączyć z FastAPI przez HTTPS/localhost;
- dodać czat, status, historię i ustawienia;
- dodać parowanie urządzenia oraz uwierzytelnienie.

**Kryterium ukończenia:** aplikacja desktopowa może łączyć się z backendem i obsługiwać podstawową rozmowę.

### Faza 4 — Pamięć i RAG

- dodać trwałą pamięć rozmów;
- dodać import dokumentów i indeksowanie;
- wyświetlać źródła/cytowania;
- zapewnić eksport i usuwanie danych.

### Faza 5 — Orkiestracja i integracje

- dodać Planner i Agent Manager;
- wdrożyć approval workflow;
- dodać klienta MCP;
- dodać adapter Forgejo/GitHub;
- dodać zewnętrzne AI tylko po skonfigurowaniu polityk prywatności i kosztów.

### Faza 6 — Narzędzia i hardening

- sandbox terminala i plików;
- allowlist i limity zasobów;
- audyt, backup, monitoring;
- testy prompt injection, autoryzacji i odtwarzania po awarii.

---

## 13. Plan testów i kryteria jakości

### Testy funkcjonalne

- backend uruchamia się i odpowiada na health check;
- Ollama adapter wykonuje zapytanie i obsługuje timeout;
- llama.cpp adapter działa niezależnie od Ollama;
- Model Router wykrywa brak runtime i wybiera fallback;
- Task Manager zachowuje status po restarcie;
- approval blokuje akcję do czasu zgody;
- odmowa zgody nie uruchamia narzędzia;
- audit log zapisuje udane i nieudane operacje;
- UI pokazuje streaming i status zadania;
- RAG podaje cytowane źródła i nie udaje odpowiedzi, gdy brak dowodów.

### Testy bezpieczeństwa

- brak sekretów w repozytorium;
- tokeny API nie trafiają do logów;
- narzędzia działają z minimalnymi uprawnieniami;
- próba wyjścia poza katalog sandbox jest blokowana;
- prompt injection z dokumentu/strony nie może nadpisać polityki systemowej;
- działania destrukcyjne wymagają zatwierdzenia;
- zdalny dostęp jest szyfrowany i uwierzytelniony;
- kopia zapasowa może zostać odtworzona.

### Minimalne standardy repo

- testy i lint uruchamiane w CI;
- przegląd zmian przed merge;
- `.env` i tokeny poza Git;
- zależności przypięte/zarządzane świadomie;
- dokumentowanie decyzji architektonicznych (ADR);
- wersjonowanie API i migracji bazy.

---

## 14. Koszty i ograniczenia — podejście oszczędne

Aby zminimalizować koszt i złożoność:

- lokalne modele jako domyślny backend;
- chmurowe API wyłącznie jako opcjonalny fallback/delegat;
- SQLite na start;
- jeden backend FastAPI zamiast wielu mikroserwisów;
- Ollama najpierw, llama.cpp jako drugi backend po MVP;
- brak Kubernetes na początkowym etapie;
- brak Redis, jeśli nie ma potrzeby kolejek/współdzielonego cache;
- brak osobnego vector DB, dopóki SQLite/rozszerzenie lub pgvector nie wystarczą;
- uruchamiać tylko te usługi, które są potrzebne w danej fazie.

---

## 15. Ryzyka i otwarte kwestie

| Kwestia | Dlaczego ważna | Co trzeba ustalić |
|---|---|---|
| Dokładny GPU AMD | Wpływa na ROCm, Vulkan i obsługiwane modele | Model GPU i VRAM |
| RAM i CPU | Wpływa na dobór i kwantyzację modeli | Model CPU, RAM |
| System serwera | Wpływa na sterowniki, pakiety i deployment | Dystrybucja, wersja, kernel |
| Zdalny dostęp | Powiększa powierzchnię ataku | VPN/TLS, tożsamość urządzeń, firewall |
| Muse.ai | API i model delegowania niezweryfikowane | Oficjalna dokumentacja i uprawnienia |
| Forgejo vs GitHub | Wybór hostingu i integracji | Czy GitHub ma być główny, a Forgejo lokalny, czy odwrotnie |
| Licencja | Wpływa na możliwość publikacji i użycia zależności | Wybrać licencję dla własnego kodu po audycie zależności |
| Android/Termux/Shizuku | Niejasny zakres urządzeń mobilnych | Czy telefon ma być klientem, pilotem czy hostem narzędzi |
| Model lokalny | Wpływa na pamięć, jakość i szybkość | Zadania, języki, rozmiar, licencja modelu |

---

## 16. Aktualny stan wykonania — 25 grudnia 2026

Ta sekcja jest celowo rygorystyczna. Plan nie jest dowodem wykonania.

| Element | Stan | Uwagi |
|---|---|---|
| Wizja i kierunek Jarvis | Ustalony na poziomie koncepcji | Własny core, server-desktop, półautonomia, AMD, minimalny koszt |
| Architektura modułowa | Zaproponowana | Wymaga ADR i implementacji |
| Stos FastAPI/Tauri/Svelte | Zaproponowany | Nie potwierdzono instalacji |
| Ollama | Zaplanowana | Brak potwierdzenia instalacji/uruchomienia na serwerze |
| llama.cpp | Wybrany jako drugi runtime | Nie pobrano źródeł w tym środowisku; build nie powstał |
| Build CPU llama.cpp w środowisku roboczym | Zablokowany | `git clone` nie mógł rozwiązać `github.com` (błąd DNS) |
| Build AMD ROCm/HIP/Vulkan | Niewykonany | Brak dostępu do docelowego sprzętu i brak dokładnego modelu GPU |
| Repozytorium Jarvis na GitHub | Nieutworzone / niepotwierdzone | Dostępna integracja GitHub nie udostępnia operacji create repository |
| Konto GitHub | Połączone | Integracja zwróciła listę repozytoriów konta `sebagrz442-Creator`; na zwróconej liście nie było repo Jarvis |
| Repozytorium llama.cpp | Upstream wskazany | https://github.com/ggml-org/llama.cpp |
| Repozytorium Forgejo | Planowane | Brak potwierdzonej instalacji/integracji |
| Issue JARVIS-001–026 | Zaplanowane | Lista w tym dokumencie nie oznacza, że issue zostały utworzone na GitHub |
| Programy z sekcji 6 | Zaplanowane | Nie należy zakładać, że którykolwiek został zainstalowany |
| Kod aplikacji/backendu | Niepotwierdzony | Nie ma potwierdzonego commit/PR ani uruchomionego MVP |

### Fakty o próbie wykonania w tej sesji

- Sprawdzono listę repozytoriów widocznych przez połączoną integrację GitHub. Użytkownik ma dostęp do konta `sebagrz442-Creator`; w zwróconych repozytoriach nie pojawił się projekt Jarvis.
- Sprawdzono dostępne akcje GitHub. Można zarządzać repozytoriami/plikami/issue, ale lista narzędzi nie zawiera akcji tworzenia nowego repozytorium.
- Próba pobrania `https://github.com/ggml-org/llama.cpp.git` z tego środowiska nie powiodła się z powodu błędu DNS (`Could not resolve host: github.com`). Z tego powodu nie wykonano konfiguracji CMake ani kompilacji.
- Środowisko robocze zgłosiło Linux x86_64, 3 dostępne CPU i brak wykrytej karty GPU. Nie jest to docelowy serwer użytkownika i nie może potwierdzić zgodności AMD.

---

## 17. Następne konkretne kroki

1. Potwierdzić specyfikację docelowego komputera/serwera: dystrybucja Linux, CPU, RAM, dokładny model AMD GPU i VRAM.
2. Utworzyć repozytorium GitHub `jarvis-core` (proponowana nazwa; decyzję o public/private podjąć przed utworzeniem). Dodać ten dokument do `docs/JARVIS_PROJECT_MASTER_BRIEF_PL.md`.
3. Zainicjować monorepo i CI — bez instalowania wszystkich późniejszych usług.
4. Uruchomić FastAPI + SQLite + Ollama jako pierwsze end-to-end MVP.
5. Pobrać i skompilować llama.cpp na docelowej maszynie: najpierw CPU test, potem kompatybilny backend AMD.
6. Zaimplementować wspólny interfejs LLM i Model Router.
7. Dopiero potem rozwijać desktop UI, pamięć/RAG, MCP, agentów i zaawansowaną automatyzację.

---

## 18. Oficjalne repozytoria i materiały referencyjne

Repozytoria upstream:

- Ollama — https://github.com/ollama/ollama
- llama.cpp — https://github.com/ggml-org/llama.cpp
- Tauri — https://github.com/tauri-apps/tauri
- Model Context Protocol — https://github.com/modelcontextprotocol
- LiteLLM — https://github.com/BerriAI/litellm
- OpenHands — https://github.com/All-Hands-AI/OpenHands
- AnythingLLM — https://github.com/Mintplex-Labs/anything-llm
- Open WebUI — https://github.com/open-webui/open-webui
- Playwright — https://github.com/microsoft/playwright
- PostgreSQL — https://github.com/postgres/postgres
- Forgejo — https://codeberg.org/forgejo/forgejo

Dokumentacja i licencje każdej zależności muszą być sprawdzone przed włączeniem jej do produktu. Link do repozytorium nie oznacza automatycznie zgody na kopiowanie kodu lub brak ograniczeń licencyjnych.

---

## 19. Krótki prompt startowy dla kolejnego AI

> Pracujesz nad projektem Jarvis. Najpierw przeczytaj cały `JARVIS_PROJECT_MASTER_BRIEF_PL.md`. Aktualny kierunek: własny modularny Jarvis Core, backend FastAPI na Linux server, aplikacja desktopowa Tauri 2 + Svelte + TypeScript, dwa lokalne runtime AI (Ollama i llama.cpp), Model Router, SQLite na MVP, później opcjonalnie PostgreSQL/pgvector, MCP, Forgejo/GitHub i delegowanie zadań do innych AI. Autonomia jest półautonomiczna: działania wysokiego ryzyka wymagają jawnej zgody użytkownika i są audytowane. Priorytety to niski koszt, lokalne AI, natywna aplikacja, serwer i współpraca z innymi AI. Nie zakładaj, że repozytorium Jarvis, kod, instalacje lub kompilacja już istnieją. Najpierw sprawdź stan repo/serwera, potwierdź dokładny model GPU AMD oraz system, a następnie realizuj backlog od JARVIS-001. Nie wdrażaj zbędnej infrastruktury przed działającym MVP.

---

**Koniec dokumentu.** Aktualizuj sekcję 16 po każdym rzeczywistym wdrożeniu, commicie, teście lub zmianie decyzji. Zachowuj historię zmian i nigdy nie oznaczaj planu jako wykonanego bez weryfikacji.