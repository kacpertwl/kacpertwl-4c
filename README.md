# Notatnik v2 — specyfikacja notatnika i przegląd (Zadanie 4.3)

Rozbudowa repozytorium `notatnik-v2` o specyfikację pierwszej funkcji [`specs/001-notatnik/spec.md`](specs/001-notatnik/spec.md), zweryfikowaną w świeżej sesji przez recenzenta widzącego wyłącznie `konstytucja.md` i `specs/001-notatnik/spec.md`.

---

## 1. Wynik przeglądu specyfikacji w świeżej sesji

Recenzent (agent w świeżej sesji bez dostępu do `README.md` ani `decyzje/`) otrzymał wyłącznie `konstytucja.md` i pierwszą wersję `specs/001-notatnik/spec.md` (commit 1):

- **Pliki, które utworzyłby recenzent w planie wdrożenia:**
  1. `Notatnik.csproj` — plik projektu .NET desktopowego na Windows bez dodatkowych paczek NuGet (zgodnie z pkt 6 konstytucji).
  2. `Models/NoteEntry.cs` — model wpisu (znacznik czasu, tytuł, treść, format listy).
  3. `Services/NotesFileStore.cs` — odczyt, parsowanie i zapis `notatki.md` w UTF-8 z obsługą błędów I/O.
  4. `App.xaml` i `App.xaml.cs` — punkt wejścia aplikacji z bazowego szablonu.
  5. `MainWindow.xaml` i `MainWindow.xaml.cs` — interfejs po polsku i spięcie zdarzeń z magazynem pliku.
- **Wycieki wykryte i poprawione w commicie 2:**
  - Usunięto z sekcji `Do ustalenia` detal implementacyjny z planu (*„czy zapis odbywa się przez plik tymczasowy i bezpieczną podmianę”*) i zastąpiono go pytaniem o efekt dla danych użytkownika.
  - Usunięto z sekcji `Do ustalenia` odwołanie do wewnętrznych artefaktów spoza specyfikacji (*„problem zauważony w dzienniku Budowy 2 i w skutkach decyzji 0001”*).
  - Recenzent zwrócił też uwagę na `dotnet build` w K9 jako konkretne narzędzie budowania — kryterium pozostawiono w `spec.md` zgodnie z konwencją lekcji (gdzie wynik `dotnet build` jest dopuszczalnym poleceniem sprawdzającym), natomiast sam wybór konkretnego szablonu desktopowego przeniesiony zostaje do przyszłego `plan.md`.
- **Pytania i luki doprecyzowane lub przeniesione do `Do ustalenia`:**
  - Doprecyzowano lokalizację `notatki.md` (*w folderze programu*), zasady białych znaków/nowych linii w tytule, format pozycji listy (`YYYY-MM-DD HH:mm — Tytuł`), zachowanie kolejności względem pliku oraz początkowy stan obszaru podglądu.
  - Do `## Do ustalenia` dopisano luki wskazane przez recenzenta: obsługę uszkodzonego lub ręcznie zmienionego pliku `notatki.md` (inne kodowanie, tekst przed pierwszym nagłówkiem, inny myślnik) oraz zachowanie przy zamykaniu okna z niezapisaną treścią i czas wygaszania komunikatu statusu.

---

## 2. Pięć zdań przepisanych na kryteria akceptacji

Poniższe pięć zdań z zadania przepisano na format `Kiedy …, to …` wraz z dopisanym `Sprawdzenie: …`. Przy zdaniach niejednoznacznych wskazano decyzję konieczną do podjęcia i przeniesiono ją do sekcji `## Do ustalenia` w [`specs/001-notatnik/spec.md`](specs/001-notatnik/spec.md).

1. **„Program obsługuje polskie znaki.”**
   - **Kryterium:** Kiedy zapiszę notatkę zawierającą wszystkie polskie znaki diakrytyczne w tytule i treści („Zażółć gęślą jaźń — ĄĆĘŁŃÓŚŹŻ”), to zarówno w pliku `notatki.md` zapisanym w UTF-8, jak i na liście oraz w podglądzie w oknie (przed i po restarcie) wyświetlają się dokładnie te same litery bez krzaczków ani znaków zastępczych.
   - **Sprawdzenie:** Otworzyć `notatki.md` w edytorze tekstu z kodowaniem UTF-8 oraz porównać treść z listą i podglądem w oknie programu.
   - **Decyzja do podjęcia:** Nie wymaga dodatkowej decyzji — format UTF-8 i język polski są rozstrzygnięte w konstytucji i decyzji 0001.

2. **„Lista notatek jest zawsze aktualna.”** *(wymaga decyzji → `## Do ustalenia`)*
   - **Kryterium (część jednoznaczna):** Kiedy dodam nową notatkę i zapis zakończy się powodzeniem, to nowy wpis natychmiast pojawia się na pierwszej pozycji listy w oknie bez konieczności ponownego uruchamiania programu.
   - **Sprawdzenie:** Zapisać notatkę w aplikacji i sprawdzić, czy od razu jest pierwsza na liście w oknie.
   - **Jaka decyzja jest potrzebna:** Nie wiadomo, co ma oznaczać „zawsze aktualna”, gdy `notatki.md` zostanie zmodyfikowany w zewnętrznym edytorze w trakcie działania aplikacji — czy lista ma odświeżać się automatycznie po zmianie pliku na dysku, po ręcznym kliknięciu odświeżania, czy dopiero po zapisie albo restarcie (przeniesiono do `## Do ustalenia` w `spec.md`).

3. **„Zapis jest bezpieczny.”** *(wymaga decyzji → `## Do ustalenia`)*
   - **Kryterium (część jednoznaczna, wynikająca z pkt 4 konstytucji):** Kiedy plik `notatki.md` ma atrybut tylko do odczytu i kliknę zapis dla wpisanej notatki, to program nie zamyka się awaryjnie, wyświetla po polsku komunikat błędu, zachowuje wpisaną treść w polach formularza i nie modyfikuje istniejącego pliku `notatki.md`.
   - **Sprawdzenie:** Nadać plikowi `notatki.md` atrybut tylko do odczytu, kliknąć zapis i sprawdzić komunikat w oknie, pola formularza oraz zawartość pliku na dysku.
   - **Jaka decyzja jest potrzebna:** Słowo „bezpieczny” nie rozstrzyga, jak program ma zachować się przy wyłącznej blokadzie pliku przez inny proces oraz jak zabezpieczyć dotychczasowy plik przed uszkodzeniem w razie przerwania zapisu w połowie operacji (przeniesiono do `## Do ustalenia` w `spec.md`).

4. **„Pusta notatka nie jest zapisywana.”** *(wymaga decyzji → `## Do ustalenia`)*
   - **Kryterium (wariant dla obu pustych pól):** Kiedy zostawię puste zarówno pole tytułu, jak i pole treści, a następnie spróbuję zapisać notatkę, to plik `notatki.md` nie zostaje utworzony ani zmieniony, a na liście nie pojawia się nowy wpis.
   - **Sprawdzenie:** Sprawdzić datę modyfikacji (lub brak) pliku `notatki.md` oraz liczbę wpisów na liście przed i po próbie zapisu.
   - **Jaka decyzja jest potrzebna:** W naszym formacie z Budowy 2 pusty tytuł dostaje wartość zastępczą `Bez tytułu`, więc trzeba zdecydować, czy „pustą notatką” jest tylko przypadek obu pustych pól, czy także pusta treść przy wpisanym tytule, oraz czy zapis blokujemy nieaktywnym przyciskiem, czy komunikatem walidacji po polsku (przeniesiono do `## Do ustalenia` w `spec.md`).

5. **„Program działa po ponownym uruchomieniu.”**
   - **Kryterium:** Kiedy zapiszę dwie notatki, zamknę program i uruchomię go ponownie, to lista w oknie wyświetla oba wcześniej zapisane wpisy w tej samej kolejności (najnowszy na górze), a dopisanie trzeciej notatki dodaje ją nad nimi bez utraty poprzednich.
   - **Sprawdzenie:** Policzyć wpisy na liście i w pliku `notatki.md` przed zamknięciem aplikacji, tuż po ponownym uruchomieniu oraz po zapisie trzeciej notatki.
   - **Decyzja do podjęcia:** Nie wymaga osobnej decyzji (chyba że dotyczy ręcznie zepsutego pliku między uruchomieniami — ten brzegowy przypadek dopisano do `## Do ustalenia`).

---

## 3. Prompt z pokazu („Fiszki”) rozsortowany do czterech plików

*(Uwaga metodologiczna: lokalne pliki `DECISIONS.md` trzech agentów z pokazu z lekcji 2a nie były dołączone do tego repozytorium, więc poniższa analiza opiera się na pełnym tekście `prompt.txt` z lekcji 2a oraz opisanych w tej lekcji punktach decyzyjnych pozostawionych agentom.)*

### Konstytucja (`konstytucja.md`) — co jest zawsze prawdą o programie
- `Build a desktop flashcard application called "Fiszki" for learning vocabulary.` *(tożsamość i ogólny cel produktu)*
- `No external NuGet packages unless you decide one is truly necessary. If you add one, record why in DECISIONS.md.` *(stałe ograniczenie zależności projektu — druga część o zapisie w `DECISIONS.md` należy już do zasad pracy agenta)*
- `8. All UI text is in Polish, with correct diacritics (ą ć ę ł ń ó ś ź ż), wherever Polish spelling requires them.` *(stała zasada języka interfejsu dla każdej funkcji)*

### Specyfikacja (`spec.md`) — co ma powstać, dla kogo, czego nie robi, po czym poznam
- `1. The user can create decks (for example "Angielski — unit 3") and delete them. In the Polish UI a deck is called "zestaw" (plural "zestawy") — do not use the word "talia".`
- `2. Inside a deck the user can add, edit and delete cards. A card has a front (question) and a back (answer).`
- `3. Review mode: the app shows the front of a card and a text box where the user types the answer. Next to it is a "Sprawdź" button, which is disabled until the user has typed something. After "Sprawdź" the app shows the correct back and says whether the typed answer matched. How strict the comparison is (letter case, spaces, diacritics) — you decide, and record it. Then the user marks the card "Umiem" or "Nie umiem". Cards marked "Nie umiem" must come back sooner than cards marked "Umiem". How much sooner — you decide.` *(wymagania funkcjonalne plus dwie luki, które w czystej specyfikacji powinny trafić do `[DO USTALENIA]`)*
- `4. Everything persists between runs of the application. Storage format and location — you decide.` *(wymaganie trwałości + luka decyzyjna)*
- `5. The list of decks shows, for each deck, how many cards are due for review today.`
- `6. On first run the app must not start empty: create three example decks, each pre-filled with a few sample cards, so there is something to try immediately. Seed them only when no saved data exists yet.`
- `7. The app has an "Instrukcja" button. It shows, in Polish, a short guide: how to use the app and how to review scheduling logic works (when a card comes back after "Umiem" and after "Nie umiem").`
- `The task is done when dotnet build finishes with no errors and dotnet run starts the application.` *(jedyne kryterium odbioru, choć bez sprawdzeń funkcjonalnych dla wymagań 1–8)*

### Plan (`plan.md`) — jak to zbudować (narzędzia, stos, struktura)
- `C# on .NET 8, WPF, Windows.` *(wybór technologii i platformy)*
- `Create the project in the current directory (it is already created and empty). The project name is Fiszki.` *(struktura i nazwa projektu)*
- *(Pozostałe trzy reguły z sekcji `Rules:` — zakaz zadawania pytań, zapisywanie wyborów w `DECISIONS.md` oraz napisanie `README.md` po polsku — to instrukcje procesu pracy agenta, odpowiednik pliku reguł `AGENTS.md`, a nie plan architektury kodu.)*

### Zadania (`tasks.md`) — w jakich krokach i po czym poznać, że krok jest skończony
- **Brak jakichkolwiek linii w prompcie.** Prompt nie dzieli pracy na małe, kolejno weryfikowane kroki ani nie definiuje dla nich warunków „gotowe, gdy”.

### Wniosek: czego prompt nie miał wcale i co to kosztowało
Prompt z pokazu **nie miał wcale pliku zadań (`tasks.md`)** (ani kompletnego `plan.md` w miejscach oznaczonych „you decide”), co — sądząc po opisanych w lekcji 2a różnicach w plikach `DECISIONS.md` trzech agentów — kosztowało utratę powtarzalności i kontroli: każdy z trzech agentów zbudował w jednym dużym kroku inną aplikację (z innym formatem zapisu danych, innym algorytmem powtórek i inną surowością porównywania odpowiedzi), a o podjętych założeniach człowiek dowiadywał się dopiero po fakcie z `DECISIONS.md` zamiast przed napisaniem kodu.

---

# Archiwum: Notatnik v2 — konstytucja i pierwsza decyzja (Zadanie 4.2)

Repozytorium startowe projektu **Notatnik v2**, rozpoczęte od zdefiniowania niezmiennych zasad programu (`konstytucja.md`) oraz pierwszej decyzji architektonicznej (`decyzje/0001-format-pliku-notatek.md`) przed napisaniem pierwszej linii kodu.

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

## 2. Zasada z szablonu konstytucji Spec Kit

- **Wybrana zasada:** `II. CLI Interface` — *„Every library exposes functionality via CLI; Text in/out protocol: stdin/args → stdout, errors → stderr; Support JSON + human-readable formats”*.
- **Dlaczego dla notatnika byłaby bez sensu:** Dla jednoosobowego notatnika okienkowego pracującego na jednym lokalnym pliku Markdown wymóg wystawiania każdej funkcji przez interfejs CLI z protokołem stdin/stdout i obsługą formatu JSON byłby zbędnym narzutem technicznym bez żadnej korzyści dla użytkownika.

## Źródła
- Szablon konstytucji GitHub Spec Kit (`constitution-template.md`): https://github.com/github/spec-kit/blob/main/templates/constitution-template.md (wersja raw: https://raw.githubusercontent.com/github/spec-kit/main/templates/constitution-template.md), data odczytania: 1 grudnia 2026 r.
- Opis pokazu „Fiszki” (`na-zywo-agent-buduje-aplikacje`): https://ttcmd.vercel.app/moduly/02-warsztat/na-zywo-agent-buduje-aplikacje, data odczytania: 8 grudnia 2026 r.
