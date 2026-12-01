# 0001 — Format pliku z notatkami

## Kontekst
Zgodnie z punktem 3 konstytucji notatki muszą być przechowywane lokalnie w otwartym formacie tekstowym, czytelnym i możliwym do edycji w dowolnym edytorze bez uruchamiania aplikacji. W poprzednim projekcie (Budowa 2, repozytorium `kacpertwl-3b`) przetestowano pięć rund próśb do modelu: przy pierwszym uruchomieniu Rundy 1 model sam podzielił wpisy na osobne pliki `notatka_YYYYMMDD_HHMMSS.txt`, a przy powtórzeniu tej samej prośby wygenerował pojedynczy plik `notes.json`. Dopiero doprecyzowanie i przykłady w Rundach 2–4 ustabilizowały jednolity, czytelny dla człowieka zapis w pojedynczym pliku Markdown.

## Decyzja
Wszystkie notatki zapisywane są w jednym pliku tekstowym `notatki.md` w kodowaniu UTF-8. Każdy wpis rozpoczyna się od nagłówka drugiego poziomu w formacie `## YYYY-MM-DD HH:mm — Tytuł` (z myślnikiem typu em-dash `—`; gdy pole tytułu jest puste, wpis otrzymuje tytuł zastępczy `Bez tytułu`), bezpośrednio pod nagłówkiem znajduje się jedno- lub wielolinijkowa treść notatki, kolejne wpisy oddziela jedna pusta linia, a najnowsza notatka zawsze trafia na samą górę pliku.

## Odrzucone
- **Osobne pliki `.txt` dla każdej notatki** (`notatka_YYYYMMDD_HHMMSS.txt` z Rundy 1) — przy codziennym dodawaniu wpisów katalog szybko zamienia się w trudny do przeglądania zbiór plików, a przejrzenie kilku notatek naraz w zwykłym edytorze wymaga otwierania każdego pliku osobno.
- **Pojedynczy plik `notes.json`** (z powtórki Rundy 1) — wygodny do automatycznego parsowania w kodzie, ale nieczytelny dla człowieka i podatny na uszkodzenie przy ręcznej edycji w zwykłym edytorze (np. brakujący przecinek lub niepoprawnie ucieczkowany znak nowej linii psuje cały plik).

## Skutki
- **Przepisywanie całego pliku przy każdym zapisie:** umieszczenie najnowszej notatki na górze uniemożliwia proste dopisanie na końcu pliku; aplikacja musi wczytać całą zawartość `notatki.md`, połączyć ją z nowym wpisem i zapisać całość na nowo, co przy błędzie dysku lub wyłącznej blokadzie pliku przez inny proces stwarza ryzyko utraty historii i wymusza obsługę wyjątków zapisu.
- **Kolizja nagłówków Markdown w treści:** rozpoznawanie notatek przez sprawdzanie, czy linia zaczyna się od `## `, powoduje, że wpis zawierający w treści własny podtytuł `## ...` zostaje błędnie potraktowany na liście jako osobna notatka.
- **Brak jednoznacznego separatora wpisów i sekund w dacie:** znacznik czasu bez sekund (`YYYY-MM-DD HH:mm`) nie rozróżnia kolejności dwóch wpisów z tej samej minuty przy ręcznym sortowaniu, a oddzielanie notatek samą pustą linią utrudnia wyodrębnienie lub usunięcie pojedynczej notatki, jeśli jej treść zawiera akapity oddzielone pustym wierszem.
- **Skalowanie w jednym pliku:** wraz ze wzrostem liczby notatek wczytywanie i przepisywanie całego pliku bez indeksowania czy stronicowania staje się coraz wolniejsze.
