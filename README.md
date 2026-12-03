# Integracje Allegro REST API

Publiczna dokumentacja lokalnych narzędzi do obsługi sprzedaży na Allegro.

**Kontakt techniczny i opieka nad integracjami:** [krzysztofkrys@btop.pl](mailto:krzysztofkrys@btop.pl).

Dokumentacja opisuje wspólny sposób działania projektów korzystających z Allegro REST API. Narzędzia są uruchamiane na komputerze operatora albo w jego prywatnym środowisku. Ta strona jest miejscem opisu integracji i kontaktu z jej opiekunem.

## Cel i użytkownicy

Integracje wspierają sprzedawców oraz upoważnionych operatorów w obsłudze ofert, przygotowywaniu zmian i porównywaniu danych sprzedażowych. Mogą być obsługiwane z lokalnego programu, panelu lub środowiska pracy programistycznej, w tym Codex.

Dostęp do konta Allegro odbywa się po autoryzacji jego właściciela. Projekt może obsługiwać własne konto sprzedawcy lub konta klientów, o ile jego rejestracja i uprawnienia pozwalają na taki sposób wykorzystania.

## Zakres działania

Wspólna warstwa integracyjna obejmuje autoryzację, identyfikację konta i komunikację z oficjalnym API. Szczegółowe zadania zależą od modułów konkretnego projektu.

| Obszar | Zastosowanie |
| --- | --- |
| Konto | Potwierdzenie ID i loginu sprzedawcy przed pracą. |
| Oferty i produkty | Odczyt ofert, cen, dostępności, opisów, zdjęć, parametrów i powiązań produktowych. |
| Audyty | Porównanie danych oraz przygotowanie raportów i propozycji zmian. |
| Zarządzanie ofertami | Tworzenie lub aktualizacja ofert po zleceniu operatora, w zakresie wdrożonym w danym projekcie. |
| Multipaki | Przygotowanie ofert zawierających określoną liczbę sztuk oraz obliczenie ich cen według konfiguracji. |
| Zamówienia | Odczyt danych potrzebnych do obsługi lub analiz, jeżeli projekt ma taki moduł i uprawnienie. |
| Systemy zewnętrzne | Opcjonalne porównanie danych z Base lub innym wskazanym systemem, korzystając z osobnego połączenia. |

Tabela opisuje rodzinę zastosowań, a nie zestaw funkcji dostępnych w każdej instalacji. Włączenie dodatkowego modułu wymaga jego rzeczywistego wdrożenia i właściwych uprawnień. Zakres promocji, reklam, płatności, wysyłek lub innych operacji nie wynika automatycznie z samego podłączenia API.

## Połączenie konta

Lokalne integracje mogą korzystać z OAuth Device Flow. Operator rozpoczyna połączenie w programie, otrzymuje link i kod, a następnie przechodzi do Allegro i zatwierdza dostęp. Dane logowania do konta wpisuje w serwisie Allegro.

Po zakończeniu autoryzacji integracja sprawdza konto przez `GET /me`. Następne operacje wykonuje w kontekście potwierdzonego sprzedawcy. Jeśli projekt wykorzystuje inną obsługiwaną ścieżkę OAuth, jej wybór i sposób połączenia powinny być opisane w profilu tego projektu.

## Uprawnienia i ich wykorzystanie

Wymagany zestaw uprawnień zależy od funkcji danej instalacji. Poniższe zakresy są przypisywane do konkretnych zastosowań:

| Scope | Cel w integracji |
| --- | --- |
| `allegro:api:profile:read` | Odczyt ID i loginu do potwierdzenia konta. |
| `allegro:api:sale:offers:read` | Pobieranie listy i szczegółów ofert oraz danych potrzebnych do ich analizy. |
| `allegro:api:sale:offers:write` | Tworzenie lub zmiana ofert w ramach zleconych operacji. |
| `allegro:api:orders:read` | Odczyt zamówień, jeżeli wymaga tego wdrożony moduł. |

Odczyt profilu może technicznie udostępniać więcej danych niż ID i login. Warstwa potwierdzania konta powinna zachowywać tylko potrzebne identyfikatory. Dodatkowe zakresy dostępu należy opisać wraz z funkcją, która ich używa; powyższa tabela nie jest zleceniem rozszerzenia uprawnień.

## Odczyty i zapisy

Podłączenie konta lub wykonanie testu połączenia służy sprawdzeniu dostępu. Zmiany ofert, cen i stanów wynikają z osobnego zlecenia operatora albo jawnie włączonej konfiguracji konkretnego modułu.

Standard pracy obejmuje odczyt danych przed zmianą, zapis wyłącznie objętych nią pól oraz kontrolę wyniku. Niepewny wynik utworzenia zasobu wymaga sprawdzenia stanu przed ponowieniem. Zadania masowe korzystają z identyfikatorów ofert i lokalnej historii wykonania.

## Dane i bezpieczeństwo

Tokeny OAuth, Client Secret, dane klientów i historia operacyjna znajdują się w prywatnym środowisku instalacji. Publiczne repozytorium zawiera dokumentację, nie poświadczenia ani dane kont.

Konfiguracja projektu powinna określać sposób zabezpieczenia sekretów, dostępu do plików i ewentualnego lokalnego panelu. Poszczególne konta i środowiska produkcyjne oraz testowe są rozdzielane. Obsługa wielu sprzedawców wymaga odrębnych autoryzacji i odseparowania ich danych.

Dane zamówień są pobierane tylko w zadaniach, które ich wymagają. Raporty publiczne i dokumentacja nie zawierają danych kupujących. Czas przechowywania oraz miejsce zapisów roboczych należy określić w danej instalacji, odpowiednio do jej zastosowania.

## Identyfikacja przez User-Agent

Każda aplikacja powinna wysyłać identyfikator zgodny z jej rejestracją w Allegro Developer Apps. Wartość zawiera nazwę, wersję i adres dokumentacji:

```text
NAZWA_APLIKACJI/WERSJA (+PUBLICZNY_ADRES_DOKUMENTACJI)
```

Powyższy zapis jest opisem formatu. W rzeczywistym nagłówku trzeba podać dane konkretnej aplikacji i działający adres tej strony lub repozytorium.

Wspólny adres dokumentacji może opisywać kilka zgodnych projektów tej samej rodziny. Nazwa w nagłówku nadal identyfikuje konkretną zarejestrowaną aplikację. Różnice funkcji, uprawnień i sposobu udostępniania należy opisać w jej profilu. W przypadku innego opiekuna projektu trzeba również wskazać właściwy kontakt.

Format należy sprawdzić w [generatorze i walidatorze Allegro](https://apps.developer.allegro.pl/user-agent). Potwierdzenie odczytu API nie zastępuje sprawdzenia faktycznie wysyłanego nagłówka.

## Dostęp i weryfikacja

Integracje nie mają wspólnego publicznego panelu rejestracji. Dostęp do konkretnego projektu, wymagania lokalnej instalacji oraz informacje potrzebne do jego weryfikacji udostępnia opiekun pod adresem [krzysztofkrys@btop.pl](mailto:krzysztofkrys@btop.pl).

Podstawowy scenariusz weryfikacji: autoryzować wskazane konto, potwierdzić jego tożsamość, pobrać listę ofert i odczytać szczegóły jednej z nich. Sprawdzić również nagłówek User-Agent wysłany przez klienta HTTP. Scenariusze zapisu należy ustalić osobno dla wdrożonych funkcji, z użyciem odpowiedniego środowiska i uzgodnionych danych.

Ta wspólna dokumentacja nie nadaje każdemu projektowi statusu produkcyjnego. Jego aktualny status, nazwa rejestrowa, wersja, funkcje i ewentualne ograniczenia powinny być wskazane w profilu konkretnej aplikacji. Wzór takiego profilu znajduje się w pliku [PROFIL_APLIKACJI.md](PROFIL_APLIKACJI.md).

## Oficjalne źródła

- [Allegro REST API — dokumentacja zasobów](https://developer.allegro.pl/documentation)
- [Informacje podstawowe i wymagania dokumentacji](https://developer.allegro.pl/tutorials/informacje-podstawowe-b21569boAI1)
- [OAuth i zakresy uprawnień](https://developer.allegro.pl/tutorials/uwierzytelnianie-i-autoryzacja-zlq9e75GdIR)
- [FAQ Allegro REST API](https://developer.allegro.pl/faq/)
- [Generator i walidator User-Agent](https://apps.developer.allegro.pl/user-agent)

Aktualizacja dokumentacji: **3 grudnia 2026 r.**
