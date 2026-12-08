# 001 — Notatnik v2: zapis i przegląd notatek

## Cel
Jedna osoba zapisuje krótkie notatki tekstowe w jednej chwili i przegląda wcześniejsze wpisy bez otwierania osobnego edytora. Program zapisuje wszystko w jawnym pliku tekstowym w taki sposób, aby użytkownik mógł go w każdej chwili przeczytać i poprawić w dowolnym edytorze tekstu.

## Dla kogo
Dla jednej osoby pracującej lokalnie na jednym komputerze, która codziennie zapisuje krótkie, jedno- lub wielolinijkowe notatki po polsku i oczekuje przewidywalnego układu pliku na dysku.

## Co robi
1. Program wyświetla pole na tytuł, wielolinijkowe pole na treść, przycisk zapisu, czytelny komunikat statusu zapisu oraz listę zapisanych notatek w kolejności od najnowszej.
2. Po zapisie nowej notatki program dodaje ją na samą górę pliku `notatki.md` w kodowaniu UTF-8 w formacie `## YYYY-MM-DD HH:mm — Tytuł` (z myślnikiem `—`), z treścią bezpośrednio pod nagłówkiem i jedną pustą linią oddzielającą kolejne wpisy; gdy tytuł jest pusty, wpis otrzymuje tytuł zastępczy `Bez tytułu`.
3. Po udanym zapisie pola formularza zostają wyczyszczone, lista notatek odświeża się o nowy wpis, a komunikat statusu potwierdza zapis po polsku.
4. Jeśli zapis do pliku `notatki.md` nie powiedzie się (np. z powodu braku uprawnień lub atrybutu tylko do odczytu), program wyświetla zrozumiały komunikat błędu po polsku, nie czyści wpisanej treści w polach formularza i nie uszkadza dotychczasowej zawartości pliku.
5. Po uruchomieniu program wczytuje wszystkie istniejące wpisy z pliku `notatki.md` w kolejności z pliku; gdy plik jeszcze nie istnieje, startuje z pustą listą i tworzy go przy pierwszym zapisie.
6. Wybranie notatki z listy pozwala odczytać jej pełną treść.

## Czego nie robi
- Nie wyszukuje, nie filtruje ani nie sortuje notatek inaczej niż według kolejności w pliku.
- Nie edytuje i nie usuwa zapisanych notatek — poprawki oraz porządkowanie historii wykonuje się w zewnętrznym edytorze tekstu.
- Nie posiada kont użytkowników, synchronizacji w chmurze ani żadnych połączeń sieciowych.
- Nie używa baz danych ani zamkniętych formatów binarnych.

## Kryteria akceptacji
- **K1 (format wpisu i wielolinijkowa treść):** Kiedy zapiszę notatkę z tytułem „Zadania domowe — część 1” oraz trzywierszową treścią, to na samej górze pliku `notatki.md` pojawia się nagłówek `## <YYYY-MM-DD> <HH:mm> — Zadania domowe — część 1`, bezpośrednio pod nim trzy linie treści, a poniżej jedna pusta linia przed wcześniejszymi wpisami. Sprawdzenie: otworzyć `notatki.md` w edytorze tekstu.
- **K2 (trwałość kolejności przy wielu wpisach):** Kiedy zapiszę pięć kolejnych notatek jedna po drugiej, to w pliku `notatki.md` znajduje się pięć nagłówków `## `, każdy z pełną treścią, a pierwszy od góry jest piąty wpis. Sprawdzenie: otworzyć `notatki.md` w edytorze i policzyć nagłówki oraz treści wszystkich pięciu wpisów.
- **K3 (polskie znaki diakrytyczne):** Kiedy zapiszę notatkę zawierającą znaki `ą ć ę ł ń ó ś ź ż` oraz `Ą Ć Ę Ł Ń Ó Ś Ź Ż` w tytule i treści, to zarówno w pliku `notatki.md`, jak i na liście w oknie po zapisie oraz po restarcie wszystkie litery są czytelne i nie zamieniają się w znaki zastępcze. Sprawdzenie: otworzyć `notatki.md` jako UTF-8 i porównać z listą w aplikacji.
- **K4 (pusty tytuł i tytuł zastępczy):** Kiedy zostawię pole tytułu puste, wpiszę niepustą treść „Kupić kawę” i zapiszę notatkę, to w `notatki.md` oraz na liście pojawia się wpis z tytułem `Bez tytułu` zamiast pustego miejsca po myślniku. Sprawdzenie: otworzyć `notatki.md` oraz sprawdzić pierwszą pozycję na liście w aplikacji.
- **K5 (pusta notatka bez treści):** Kiedy zostawię puste zarówno pole tytułu, jak i pole treści, a następnie spróbuję zapisać notatkę, to plik `notatki.md` nie zostaje zmieniony ani utworzony i nie pojawia się pusty wpis na liście. Sprawdzenie: sprawdzić datę modyfikacji lub brak pliku `notatki.md` oraz stan listy przed i po próbie zapisu.
- **K6 (start bez pliku i powrót po restarcie):** Kiedy usunę plik `notatki.md`, uruchomię program, zapiszę dwie notatki, zamknę program i uruchomię go ponownie, to pierwszy start pokazuje pustą listę bez błędu, a po restarcie lista wyświetla dokładnie te dwie zapisane notatki w kolejności od najnowszej. Sprawdzenie: usunąć `notatki.md`, wykonać zapis dwóch wpisów, zrestartować aplikację i policzyć wpisy na liście i w pliku.
- **K7 (ochrona danych przy błędzie zapisu):** Kiedy plik `notatki.md` ma ustawiony atrybut tylko do odczytu i kliknę zapis dla nowej notatki o treści „Pilne spotkanie”, to program nie zamyka się awaryjnie, wyświetla po polsku komunikat o błędzie zapisu, zachowuje wpisaną treść w polach formularza oraz pozostawia dotychczasowy plik `notatki.md` nienaruszony. Sprawdzenie: nadać atrybut tylko do odczytu plikowi `notatki.md`, kliknąć zapis, obejrzeć komunikat, pola formularza oraz zawartość pliku.
- **K8 (podgląd treści wybranej notatki):** Kiedy na liście znajdują się co najmniej dwie notatki i kliknę starszą z nich, to w oknie widoczna jest jej pełna treść odpowiadająca wpisowi w `notatki.md`. Sprawdzenie: kliknąć drugą notatkę na liście i porównać wyświetloną treść z plikiem.
- **K9 (kompilacja projektu):** Kiedy w folderze projektu uruchomię budowanie aplikacji, to projekt kompiluje się bez błędów. Sprawdzenie: wynik polecenia `dotnet build`.

## Do ustalenia
- **[DO USTALENIA]** Co dokładnie uznajemy za „pustą notatkę”, której nie wolno zapisać: czy blokada ma dotyczyć wyłącznie sytuacji, gdy puste są oba pola (tytuł i treść), czy również samej pustej treści mimo podanego tytułu, oraz czy przycisk zapisu ma być wtedy nieaktywny, czy ma pojawiać się komunikat walidacji?
- **[DO USTALENIA]** Jak powinna zachowywać się lista w oknie, gdy plik `notatki.md` zostanie zmieniony w zewnętrznym edytorze przy otwartej aplikacji (czy ma odświeżać się automatycznie, przez ręczny przycisk odświeżania, czy dopiero przy zapisie lub kolejnym uruchomieniu)?
- **[DO USTALENIA]** Jak program ma obsłużyć sytuację, w której `notatki.md` jest zablokowany wyłączną blokadą przez inny program lub proces zapisu zostanie przerwany w trakcie (czy zapis odbywa się przez plik tymczasowy i bezpieczną podmianę)?
- **[DO USTALENIA]** Jak rozpoznawać granice wpisu w `notatki.md`, jeśli treść notatki zawiera linię zaczynającą się od `## ` albo kilka akapitów oddzielonych pustym wierszem (problem zauważony w dzienniku Budowy 2 i w skutkach decyzji 0001)?
