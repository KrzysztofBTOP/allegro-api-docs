# Profil konkretnej aplikacji — wzór

Wspólny opis integracji znajduje się w [README.md](README.md). Ten plik jest wzorem do doprecyzowania konkretnego projektu. Nie opisuje istniejącej zarejestrowanej aplikacji, dopóki poniższe pola nie zostaną uzupełnione.

## Identyfikacja

- Nazwa zarejestrowana w Allegro Developer Apps: **do uzupełnienia**.
- Wersja oprogramowania: **do uzupełnienia**.
- Opiekun i kontakt: **krzysztofkrys@btop.pl**, o ile jest opiekunem tej konkretnej aplikacji.
- Status: **testy / pilotaż / produkcja — wybrać rzeczywisty**.
- Przeznaczenie: **własne konto / obsługa innych sprzedawców — wybrać zgodnie z rejestracją**.
- Środowisko i sposób uruchomienia: **do uzupełnienia**.

## Wdrożone funkcje

Wymienić tylko dostępne funkcje. Oddzielnie opisać funkcje planowane oraz takie, które wymagają dodatkowego systemu, np. Base.

## Połączenie z Allegro

Podać rzeczywisty OAuth flow i opisać, gdzie operator rozpoczyna autoryzację, jak zatwierdza ją w Allegro oraz jak sprawdzane jest połączone konto.

## Uprawnienia

Wpisać faktycznie żądane scope'y. Przy każdym wskazać moduł, wykorzystywane dane i wykonywane operacje.

## Dane i dostęp

Opisać miejsce uruchomienia, dostęp do programu, przechowywanie i ochronę tokenów oraz danych, rozdzielenie kont, czas przechowywania zapisów roboczych i sposób odebrania dostępu.

Nie wpisywać do publicznego opisu tokenów, Client Secret, haseł, danych zamówień, poświadczeń testowych ani prywatnych danych klientów.

## Weryfikacja

Podać kroki sprawdzenia wdrożonych funkcji, ograniczenia i wymagania dodatkowe. Sposób uzyskania kontrolowanego dostępu do instalacji uzgodnić przez kontakt techniczny.

Każdy projekt może mieć własny plik profilu w tym samym repozytorium. Nagłówek User-Agent może wskazywać jego publiczny adres, dzięki czemu wspólna dokumentacja pozostaje w jednym miejscu, a opis aplikacji jest jednoznaczny.
