# Matematyka bez chaosu — landing page

Responsywna strona sprzedażowa jednego e-booka PDF, przygotowana jako statyczny projekt HTML/CSS/JS.

## Aktualna konfiguracja
- Cena wyświetlana na stronie: **39,99 zł**.
- Wszystkie przyciski zakupowe kierują do: https://www.naffy.io/piatulo
- Zdjęcie w sekcji problemu jest ładowane z Unsplash.
- Mockup okładki i podglądy kart pracy są tworzone w HTML/CSS, więc nie wymagają dodatkowych plików graficznych.
- Pełny PDF nie jest umieszczony w publicznych plikach strony.

## Uruchomienie lokalne
Otwórz `index.html` w przeglądarce.

## Publikacja na Netlify
- Build command: pozostaw puste.
- Publish directory: `.` (katalog główny).
- Plik `netlify.toml` zawiera `publish = "."`.
- Po połączeniu repozytorium z Netlify wdrożenia będą uruchamiać się automatycznie po pushu na skonfigurowaną gałąź.

## Przed rozpoczęciem sprzedaży
1. Sprawdź, czy pod linkiem Naffy znajduje się właściwa oferta za 39,99 zł.
2. Upewnij się, że Naffy dostarcza pełny PDF po opłaceniu zamówienia.
3. Uzupełnij dane sprzedawcy, kontakt, regulamin, politykę prywatności i informacje wymagane przy sprzedaży treści cyfrowych.
4. Sprawdź warunki sprzedaży oraz aktualne wytyczne CKE.

## Struktura
- `index.html` — kompletna strona, style i skrypty.
- `netlify.toml` — konfiguracja publikacji statycznej.
