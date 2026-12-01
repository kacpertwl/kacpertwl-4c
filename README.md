# Notatnik v2 — konstytucja i pierwsza decyzja (Zadanie 4.2)

Repozytorium startowe projektu **Notatnik v2**, rozpoczęte od zdefiniowania niezmiennych zasad programu (`konstytucja.md`) oraz pierwszej decyzji architektonicznej (`decyzje/0001-format-pliku-notatek.md`) przed napisaniem pierwszej linii kodu.

---

## 1. Dwanaście zdań rozsortowanych do czterech miejsc

### Plik reguł (`AGENTS.md`)
- **Metoda nie może być dłuższa niż dwadzieścia linii.** — dotyczy wyłącznie stylu i struktury kodu źródłowego.
- **Nie zmieniaj plików, o które nie było prośby.** — instrukcja sterująca pracą agenta podczas edycji repozytorium.
- **Wszystkie pliki w UTF-8.** *(zdanie dwuznaczne)* — trafia do **pliku reguł**, jeśli odnosi się do plików kodu źródłowego i zasobów tworzonych przez agenta podczas programowania; jeśli natomiast dotyczy plików danych generowanych przez sam program (np. `notatki.md`), odpowiedź zależy od tego, czy chcemy zagwarantować poprawne polskie znaki jako cechę pojedynczej funkcji zapisu (**specyfikacja**), czy jako stałą gwarancję otwartości danych w całym życiu programu (**konstytucja**).

### Specyfikacja
- **Kiedy tytuł notatki jest pusty, przycisk zapisu jest nieaktywny.** — opisuje konkretne zachowanie interfejsu i funkcji zapisu przed jej implementacją.
- **Notatki sortujemy od najnowszej.** — opisuje oczekiwany sposób działania widoku i zapisu listy wpisów (kolejność może się zmienić wraz z kolejną funkcją).
- **Program uruchamia się w mniej niż dwie sekundy.** *(zdanie dwuznaczne)* — trafia do **specyfikacji**, jeśli traktujemy konkretny próg czasowy jako mierzalne kryterium akceptacji sprawdzane podczas odbioru wersji lub funkcji; odpowiedź przesuwa się do **konstytucji**, jeśli projekt przyjmuje lekkość i natychmiastowy start poniżej 2 sekund za nienaruszalną tożsamość programu, której żadna przyszła funkcja nie ma prawa poświęcić.

### Konstytucja (`konstytucja.md`)
- **Program nie wymaga połączenia z internetem.** — określa niezmienną naturę aplikacji niezależnie od dopisywanych funkcji.
- **Program jest dla jednej osoby na jednym komputerze.** — wyznacza fundamentalny zakres produktu, któremu nie może zaprzeczyć żadna specyfikacja.
- **Komunikaty o błędach są po polsku.** — realizuje ogólną zasadę języka polskiego w całym interfejsie aplikacji.
- **Dane nigdy nie opuszczają komputera użytkownika.** — twarda granica bezpieczeństwa i prywatności obowiązująca przez cały czas życia programu.

### Zapis decyzji (`decyzje/`)
- **Wybraliśmy Markdown zamiast JSON, bo plik ma być czytelny w edytorze.** — dokumentuje konkretny wybór formatu danych wraz z odrzuconą alternatywą i uzasadnieniem.
- **Zrezygnowaliśmy z wyszukiwania w tej wersji, bo wydłużyłoby tydzień o drugi.** — zapisuje świadome ograniczenie zakresu wraz z powodem projektowym.

---

## 2. Zasada z szablonu konstytucji Spec Kit

- **Wybrana zasada:** `II. CLI Interface` — *„Every library exposes functionality via CLI; Text in/out protocol: stdin/args → stdout, errors → stderr; Support JSON + human-readable formats”*.
- **Dlaczego dla notatnika byłaby bez sensu:** Dla jednoosobowego notatnika okienkowego pracującego na jednym lokalnym pliku Markdown wymóg wystawiania każdej funkcji przez interfejs CLI z protokołem stdin/stdout i obsługą formatu JSON byłby zbędnym narzutem technicznym bez żadnej korzyści dla użytkownika.

---

## Źródła
- Szablon konstytucji GitHub Spec Kit (`constitution-template.md`): https://github.com/github/spec-kit/blob/main/templates/constitution-template.md (wersja raw: https://raw.githubusercontent.com/github/spec-kit/main/templates/constitution-template.md), data odczytania: 1 grudnia 2026 r.
