# BalconyDog — Psy na balkonie

[Polski](https://tomaszjader.github.io/balcony-dog/) · [English](https://tomaszjader.github.io/balcony-dog/en/) · [简体中文](https://tomaszjader.github.io/balcony-dog/zh/)

Po lewej Biszkopt, golden retriever w niebieskiej obroży. Po prawej Luna, owczarek niemiecki w czerwonej obroży. To fikcyjna historia z balkonowej serii.

## Jak działa strona

- Trzysekundowy film można przewijać w obu kierunkach lub uruchomić przyciskiem „Posłuchaj”. Dźwięk jest domyślnie wyłączony. Przy ograniczeniu ruchu film wczytuje się na żądanie.
- Kalkulator mnoży liczbę wspólnych spacerów dziennie przez czas jednego spaceru i liczbę dni. Wstępny plan dwóch półgodzinnych wyjść dziennie daje 7 godzin tygodniowo. To przykład działania kalkulatora.
- Minutnik odlicza czas jednego spaceru bez GPS. Można go zatrzymać, wznowić i ustawić od nowa. Zmiana długości spaceru, zmiana języka i odświeżenie strony resetują odliczanie. Po zakończeniu na stronie pojawia się komunikat.
- Formularz lokalnie przygotowuje treść do skopiowania lub otwarcia w aplikacji pocztowej. Wiadomość wysyła użytkownik. Adres odbiorcy jest w plikach HTML i app.js.
- Film i zdjęcia z Higgsfielda są w katalogu assets. Kroje DM Sans i Fraunces wraz z licencjami SIL Open Font License są w katalogu fonts.

## Uruchomienie

Uruchom `python3 -m http.server 8000` w katalogu głównym i otwórz http://localhost:8000/. Strona nie wymaga kompilacji, kluczy API ani instalowania pakietów.

GitHub Pages publikuje katalog główny gałęzi `main`. Polska strona jest w katalogu głównym, angielska w `en/`, a chińska uproszczona w `zh/`. Wersje współdzielą style.css i app.js. Przy zmianach treści zachowaj wspólne identyfikatory sekcji we wszystkich trzech plikach HTML.
