# 001 — Notatnik v2: zapis i przegląd notatek

## Cel
Jedna osoba zapisuje krótkie notatki tekstowe w jednej chwili i przegląda wcześniejsze wpisy bez otwierania osobnego edytora. Program zapisuje wszystko w jawnym pliku tekstowym w taki sposób, aby użytkownik mógł go w każdej chwili przeczytać i poprawić w dowolnym edytorze tekstu.

## Dla kogo
Dla jednej osoby pracującej lokalnie na jednym komputerze, która codziennie zapisuje krótkie, jedno- lub wielolinijkowe notatki po polsku i oczekuje przewidywalnego układu pliku na dysku.

## Co robi
1. Program wyświetla pole na tytuł, wielolinijkowe pole na treść, przycisk zapisu, czytelny komunikat statusu zapisu, listę zapisanych notatek oraz obszar podglądu wybranej notatki.
2. Po zapisie nowej notatki program dodaje ją na samą górę pliku `notatki.md` w folderze programu, w kodowaniu UTF-8, w formacie `## YYYY-MM-DD HH:mm — Tytuł` (z myślnikiem `—`), z treścią bezpośrednio pod nagłówkiem i jedną pustą linią oddzielającą kolejne wpisy.
3. Wiodące i końcowe białe znaki w tytule są pomijane, znaki nowej linii wklejone do tytułu zamieniane są na spację, a tytuł pusty lub złożony wyłącznie z białych znaków otrzymuje wartość zastępczą `Bez tytułu`.
4. Po udanym zapisie pola tytułu i treści zostają wyczyszczone, lista notatek odświeża się o nowy wpis na górze, a komunikat statusu potwierdza zapis po polsku.
5. Jeśli zapis do pliku `notatki.md` nie powiedzie się (np. z powodu braku uprawnień lub atrybutu tylko do odczytu), program wyświetla zrozumiały komunikat błędu po polsku, nie czyści wpisanej treści w polach formularza i nie uszkadza dotychczasowej zawartości pliku.
6. Po uruchomieniu program wczytuje wszystkie istniejące wpisy z pliku `notatki.md` w kolejności zapisanej w pliku (gdzie nowe wpisy dopisywane są na górę, więc najnowsze są na początku listy); gdy plik nie istnieje, startuje z pustą listą i tworzy go przy pierwszym zapisie.
7. Na liście każda pozycja wyświetla datę, godzinę i tytuł (`YYYY-MM-DD HH:mm — Tytuł`), a kliknięcie pozycji pokazuje w obszarze podglądu jej pełną treść (możliwą do zaznaczenia i skopiowania); przed wyborem notatki obszar podglądu pozostaje pusty.

## Czego nie robi
- Nie wyszukuje, nie filtruje ani nie sortuje notatek inaczej niż według kolejności wpisów w pliku `notatki.md`.
- Nie edytuje i nie usuwa zapisanych notatek — poprawki oraz porządkowanie historii wykonuje się w zewnętrznym edytorze tekstu.
- Nie posiada kont użytkowników, synchronizacji w chmurze ani żadnych połączeń sieciowych.
- Nie używa baz danych ani zamkniętych formatów binarnych.

## Kryteria akceptacji
- **K1 (format wpisu i wielolinijkowa treść):** Kiedy zapiszę notatkę z tytułem „Zadania domowe — część 1” oraz trzywierszową treścią, to na samej górze pliku `notatki.md` w folderze programu pojawia się nagłówek `## <YYYY-MM-DD> <HH:mm> — Zadania domowe — część 1`, bezpośrednio pod nim trzy linie treści, a poniżej jedna pusta linia przed wcześniejszymi wpisami. Sprawdzenie: otworzyć `notatki.md` w edytorze tekstu.
- **K2 (trwałość kolejności przy wielu wpisach):** Kiedy zapiszę pięć kolejnych notatek jedna po drugiej, to w pliku `notatki.md` znajduje się pięć nagłówków `## `, każdy z pełną treścią, a pierwszy od góry jest piąty wpis. Sprawdzenie: otworzyć `notatki.md` w edytorze i policzyć nagłówki oraz treści wszystkich pięciu wpisów.
- **K3 (polskie znaki diakrytyczne):** Kiedy zapiszę notatkę zawierającą znaki `ą ć ę ł ń ó ś ź ż` oraz `Ą Ć Ę Ł Ń Ó Ś Ź Ż` w tytule i treści, to zarówno w pliku `notatki.md`, jak i na liście oraz w podglądzie po zapisie i po restarcie wszystkie litery są czytelne i nie zamieniają się w znaki zastępcze. Sprawdzenie: otworzyć `notatki.md` jako UTF-8 i porównać z listą i podglądem w aplikacji.
- **K4 (pusty tytuł i tytuł zastępczy):** Kiedy zostawię pole tytułu puste (lub wpiszę same spacje), wpiszę treść „Kupić kawę” i zapiszę notatkę, to w `notatki.md` oraz na liście pojawia się wpis z tytułem `Bez tytułu` zamiast pustego miejsca po myślniku. Sprawdzenie: otworzyć `notatki.md` oraz sprawdzić pierwszą pozycję na liście w aplikacji.
- **K5 (pusta notatka bez treści):** Kiedy zostawię puste zarówno pole tytułu, jak i pole treści, a następnie spróbuję zapisać notatkę, to plik `notatki.md` nie zostaje zmieniony ani utworzony i nie pojawia się pusty wpis na liście. Sprawdzenie: sprawdzić datę modyfikacji lub brak pliku `notatki.md` oraz stan listy przed i po próbie zapisu.
- **K6 (start bez pliku i powrót po restarcie):** Kiedy usunę plik `notatki.md`, uruchomię program, zapiszę dwie notatki, zamknę program i uruchomię go ponownie, to pierwszy start pokazuje pustą listę bez błędu, a po restarcie lista wyświetla dokładnie te dwie zapisane notatki w kolejności od najnowszej. Sprawdzenie: usunąć `notatki.md`, wykonać zapis dwóch wpisów, zrestartować aplikację i policzyć wpisy na liście i w pliku.
- **K7 (ochrona danych przy błędzie zapisu):** Kiedy plik `notatki.md` ma ustawiony atrybut tylko do odczytu i kliknę zapis dla nowej notatki o treści „Pilne spotkanie”, to program nie zamyka się awaryjnie, wyświetla po polsku komunikat o błędzie zapisu, zachowuje wpisaną treść w polach formularza oraz pozostawia dotychczasowy plik `notatki.md` nienaruszony. Sprawdzenie: nadać atrybut tylko do odczytu plikowi `notatki.md`, kliknąć zapis, obejrzeć komunikat, pola formularza oraz zawartość pliku.
- **K8 (podgląd treści wybranej notatki):** Kiedy na liście znajdują się co najmniej dwie notatki i kliknę starszą z nich, to w obszarze podglądu widoczna jest jej pełna treść odpowiadająca wpisowi w `notatki.md`. Sprawdzenie: kliknąć drugą notatkę na liście i porównać wyświetloną treść z plikiem.
- **K9 (kompilacja projektu):** Kiedy w folderze projektu uruchomię budowanie aplikacji, to projekt kompiluje się bez błędów. Sprawdzenie: wynik polecenia `dotnet build`.

## Do ustalenia
- **[DO USTALENIA]** Co dokładnie uznajemy za „pustą notatkę”, której nie wolno zapisać: czy blokada ma dotyczyć wyłącznie sytuacji, gdy puste (lub złożone z samych białych znaków) są oba pola (tytuł i treść), czy również samej pustej treści mimo podanego tytułu, oraz czy zapis ma być blokowany przez nieaktywny przycisk, czy przez komunikat walidacji po polsku?
- **[DO USTALENIA]** Co ma oznaczać „zawsze aktualna lista”, gdy plik `notatki.md` zostanie zmieniony w zewnętrznym edytorze przy otwartym programie: czy lista ma odświeżać się automatycznie po wykryciu zmiany pliku na dysku, po ręcznym kliknięciu przycisku odświeżania, czy dopiero przy zapisie lub ponownym uruchomieniu?
- **[DO USTALENIA]** Co ma się stać podczas próby zapisu, gdy plik `notatki.md` jest zablokowany wyłączną blokadą przez inny program, oraz jak zagwarantować brak uszkodzenia dotychczasowych danych w razie przerwania zapisu w połowie?
- **[DO USTALENIA]** Jak program ma rozpoznawać granice wpisu w `notatki.md`, gdy treść notatki zawiera linię zaczynającą się od `## ` lub puste wiersze oddzielające akapity?
- **[DO USTALENIA]** Jak program ma postąpić przy wczytywaniu i późniejszym zapisie pliku `notatki.md` zmodyfikowanego ręcznie w edytorze, jeśli zawiera on tekst przed pierwszym nagłówkiem, niestandardowy format nagłówka (np. zwykły łącznik `-` zamiast `—`) lub inne kodowanie niż UTF-8?
- **[DO USTALENIA]** Czy przy próbie zamknięcia okna z wpisanym, lecz niezapisanym tekstem w formularzu program ma ostrzegać użytkownika, czy zamknąć okno od razu, oraz kiedy powinien znikać komunikat statusu po udanym zapisie?
