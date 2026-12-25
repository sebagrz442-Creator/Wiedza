# Bezpieczeństwo i półautonomia Jarvis

Bezpieczeństwo jest częścią architektury od początku.

## Klasy ryzyka
| Poziom | Przykłady | Kontrola |
|---|---|---|
| Niski | Odczyt dozwolonego pliku, wyszukanie dokumentacji, podsumowanie | Automatycznie w granicach uprawnień |
| Średni | Zapis w katalogu roboczym, testy, zmiana pliku projektu | Sandbox, log, możliwość cofnięcia |
| Wysoki | Usuwanie danych, instalacja programów, zmiana systemu, nieznany skrypt, publikacja kodu, wysyłka prywatnych danych | Jawna zgoda przed wykonaniem |

## Wymagane kontrole
- najmniejsze uprawnienia (least privilege);
- allowlist komend, narzędzi, katalogów i hostów;
- izolacja terminala, kodu i przeglądarki;
- limity CPU, RAM, czasu, plików i liczby wywołań;
- podgląd dokładnej operacji przed zatwierdzeniem;
- anulowanie zadań i bezpieczne timeouty;
- audyt: kto/co/kiedy/jakie narzędzie/wynik;
- backup przed operacjami destrukcyjnymi;
- sekrety w bezpiecznym magazynie lub zmiennych środowiskowych, nigdy w Git;
- redakcja tokenów i danych prywatnych w logach;
- ochrona przed prompt injection w dokumentach, stronach i wynikach narzędzi;
- rozdzielenie polityk systemowych od niezaufanych treści zewnętrznych;
- szyfrowanie i uwierzytelnianie dostępu zdalnego.

## Zewnętrzne AI i agenci
OpenHands, modele chmurowe i przyszłe integracje nie uzyskują automatycznie uprawnień do hosta. Dostają konkretne zadanie, minimalny kontekst i jawnie przekazane narzędzia. Wynik wymaga walidacji przez Core. Operacje wysokiego ryzyka wracają do użytkownika po zgodę.

## Bezpieczne praktyki repo
Nie commitować plików .env, haseł, tokenów, kluczy SSH/API ani danych osobowych. Używać przykładowych placeholderów, skanować sekrety, przypinać zależności świadomie, przeglądać skrypty instalacyjne i ograniczać uprawnienia tokenów.

Repozytorium Wiedza jest publiczne. Nie dodawać tu prywatnych danych, haseł, tokenów, adresów, prywatnych logów ani nieprzejrzanych archiwów.
