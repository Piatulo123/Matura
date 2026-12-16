# Matematyka bez chaosu — landing page

Responsywna strona sprzedażowa jednego e-booka PDF, przygotowana jako statyczny projekt HTML/CSS/JS.

## Uruchomienie lokalne
Otwórz `index.html` w przeglądarce lub opublikuj katalog główny na Netlify.

## Publikacja na Netlify
- Build command: pozostaw puste.
- Publish directory: `.` (katalog główny).
- Plik `netlify.toml` zawiera już `publish = "."`.
- Po połączeniu repozytorium z Netlify wdrożenia będą uruchamiać się automatycznie po pushu na skonfigurowaną gałąź (domyślnie `main`).

## Przed publikacją — wymagane uzupełnienia
1. W `index.html` wpisz prawdziwą cenę.
2. Zmień adres przycisku zakupu na link do produktu/koszyka Naffy, Easycart lub innej platformy.
3. Uzupełnij dane sprzedawcy, kontakt, regulamin, politykę prywatności i informacje konsumenckie.
4. Skonfiguruj automatyczną dostawę pełnego PDF po płatności w platformie sprzedażowej. Pełny PDF nie powinien znajdować się w publicznym repozytorium.
5. Zweryfikuj finalne warunki sprzedaży i aktualne wytyczne CKE.

## Grafiki
Strona odwołuje się do następujących plików, które należy umieścić w repozytorium w katalogu `assets/`:
- `assets/mockup-matematyka.png`
- `assets/podglad-dziennik-bledow.webp`
- `assets/podglad-plan-tygodnia.webp`
- `assets/podglad-checklista.webp`
- `assets/podglad-wzory.webp`

Pliki graficzne są dołączone do paczki projektu `matematyka-bez-chaosu-strona.zip`. W bieżącej sesji mogę aktualizować pliki tekstowe GitHub, ale nie mam dostępnej operacji przesłania binarnych plików graficznych do repozytorium. Dopóki katalog `assets/` nie zostanie dodany, grafiki na stronie nie będą się wyświetlać.

## Struktura
- `index.html` — kompletna strona, style i skrypty.
- `netlify.toml` — konfiguracja publikacji statycznej.
- `assets/` — grafiki strony (do dodania z paczki ZIP).
