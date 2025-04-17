# 5. Użytkownicy

## 5.1. Administratorzy (kluczowy)

Osoby odpowiedzialne za zarządzanie systemem oraz jego konfigurację i bezpieczeństwo.

Funkcje dostępne dla administratora:
- Zarządzanie użytkownikami (tworzenie kont (np. dziennikarzy), usuwanie kont,
resetowanie haseł).
- Monitorowanie działania aplikacji i rozwiązywanie problemów technicznych.
- Moderowanie artykułów prasowych.
- Kontrolowanie bezpieczeństwa danych (ochrona przed naruszeniami i atakami).
- Generowanie raportów dotyczących aktywności użytkowników, wydajności systemu
i użycia aplikacji.

## 5.2. Kibice (użytkownicy końcowi)

Osoby śledzące swoje ulubione drużyny i zawodników, poszukujące bieżących wyników,
statystyk oraz aktualności piłkarskich.

Funkcje dostępne dla kibica:
- przeglądanie artykułów prasowych,
- przeglądanie informacji o drużynach i piłkarzach,
- śledzenie wyników meczów,
- dodawanie klubów do zakładki ulubione,
- zarządzanie ustawieniami konta.

## 5.3. Dziennikarze sportowi
Osoby korzystające z aplikacji do zbierania szczegółowych danych i statystyk,
umożliwiających tworzenie profesjonalnych artykułów, analiz i relacji sportowych.

Funkcje dostępne dla dzienikarza sportowego:
- przeglądanie i tworzenie artykułów prasowych,
- przeglądanie informacji o drużynach i piłkarzach,
- śledzenie wyników meczów,
- dodawanie klubów do zakładki ulubione,
- zarządzanie ustawieniami konta.

# 6. Diagram przypadków użycia

![diagram-przypadkow-uzycia drawio](https://github.com/user-attachments/assets/7cf8bfe0-589b-4436-af08-26c631f26fd4)

# 7. Diagramy scenariuszy przypadków użycia

## Przeglądanie artykułów prasowych

| Nazwa przypadku użycia | Przeglądanie artykułów prasowych |
|-------------------------|-------------------------------------|
| Cel | Wyświetlenie artykułu prasowego napisanego przez dziennikarza sportowego. |
| Warunki wstępne | Użytkownik musi być zalogowany. |
| Warunek zakończenia sukcesem | Artykuł został wyświetlony. |
| Stan końcowy - niepowodzenie | Artykuł nie został znaleziony. |
| Główni aktorzy | Kibic, dziennikarz sportowy. |
| Aktorzy współuczestniczący | - |
| Wywołanie | Użytkownik wybiera z zakładki *Wiadomości* artykuł. |
| Include | - |
| Extend | - |
| Główny przepływ | 1. Wybranie odpowiedniej kategorii artykułów. <br> 2. Wybranie konkretnego artykułu. <br> 3. Wyświetlenie artykułu. |
| Rozszerzenia | 3.1 Niepoprawne wyświetlenie artykułu. |

## Przeglądanie ulubionych klubów

| Nazwa przypadku użycia | Przeglądanie ulubionych klubów |
|-------------------------|----------------------------|
| Cel | Wyświetlenie klubów i lig ustawionych jako ulubione. |
| Warunki wstępne | Użytkownik musi być zalogowany. |
| Warunek zakończenia sukcesem | Lista ulubionych została wyświetlona. |
| Stan końcowy - niepowodzenie | Lista ulubionych nie została wyświetlona. |
| Główni aktorzy | Kibic, dziennikarz sportowy. |
| Aktorzy współuczestniczący | - |
| Wywołanie | Użytkownik wybiera zakładkę *Ulubione*. |
| Include | - |
| Extend | Przeglądanie informacji o klubie. |
| Główny przepływ | 1. System wczytuje listę ulubionych klubów użytkownika. <br> 2. System wyświetla listę ulubionych klubów. |
| Rozszerzenia | 2.1 System wyświetla komunikat o błędzie, jeśli wystąpił problem z wczytaniem ulubionych klubów. |

## Przeglądanie informacji o klubie 

| Nazwa przypadku użycia | Przeglądanie informacji o klubie |
|-------------------------|------------------------------|
| Cel | Wyświetlenie informacji o klubie. |
| Warunki wstępne | Użytkownik musi być zalogowany. |
| Warunek zakończenia sukcesem | Informacje o klubie zostały wyświetlone. |
| Stan końcowy - niepowodzenie | Informacje o klubie nie zostały wyświetlone. |
| Główni aktorzy | Kibic, dziennikarz sportowy. |
| Aktorzy współuczestniczący | - |
| Wywołanie | Użytkownik wybiera klub. |
| Include | - |
| Extend | Przeglądanie najważniejszych informacji o meczu. <br> Przeglądanie danych piłkarza. |
| Główny przepływ | 1. System pobiera dane dotyczące wybranego klubu z bazy danych. <br> 2. System wyświetla podstawowe informacje o klubie, takie jak: nazwa, logo, rok założenia, stadion, obecny trener. <br> 3. System wyświetla aktualne statystyki klubu, w tym: liczba rozegranych meczów, liczba zwycięstw, remisów, porażek, oraz bilans bramek w bieżącym sezonie. <br> 4. System prezentuje listę najbliższych meczów klubu wraz z datami, godzinami i przeciwnikami. <br> 5. System wyświetla listę zawodników w klubie wraz z ich imieniem i nazwiskiem oraz zdjęcie. |
| Rozszerzenia | 1.1 System wyświetla komunikat o błędzie, jeśli dane klubu nie mogą zostać pobrane z bazy danych. |

## Przeglądanie lig 

| Nazwa przypadku użycia | Przeglądanie lig |
|-------------------------|------------------|
| Cel | Wyświetlenie informacji o lidze. |
| Warunki wstępne | Użytkownik musi być zalogowany. |
| Warunek zakończenia sukcesem | Informacje o lidze zostały wyświetlone. |
| Stan końcowy - niepowodzenie | Informacje o lidze nie zostały wyświetlone. |
| Główni aktorzy | Kibic, dziennikarz sportowy. |
| Aktorzy współuczestniczący | - |
| Wywołanie | Użytkownik wybiera zakładkę *Ligi*. |
| Include | - |
| Extend | Przeglądanie najważniejszych informacji o meczu. <br> Przeglądanie informacji o klubie. |
| Główny przepływ | 1. System pobiera listę dostępnych lig z bazy danych. <br> 2. System wyświetla listę lig w formie tabeli lub kart, zawierającą podstawowe informacje. <br> 3. Użytkownik wybiera konkretną ligę z listy. <br> 4. System pobiera szczegółowe informacje o wybranej lidze. <br> 5. System wyświetla szczegółowe informacje o lidze. |
| Rozszerzenia | 1.1 System wyświetla komunikat o błędzie, jeśli lista lig nie może zostać pobrana z bazy danych. <br> 4.1 System wyświetla komunikat o błędzie, jeśli szczegółowe informacje o wybranej lidze nie zostały pobrane. <br> 5.1 Użytkownik dodaje wybrane kluby z ligi do ulubionych. <br> 5.2 System wyświetla puste pola, jeśli dane ligi są niekompletne lub nie mogą zostać wyświetlone. |

## Przeglądanie najważniejszych informacji o meczu 

| Nazwa przypadku użycia | Przeglądanie najważniejszych informacji o meczu |
|-------------------------|--------------------------------------------------|
| Cel | Wyświetlenie aktualnych wydarzeń w meczu. |
| Warunki wstępne | Użytkownik musi być zalogowany. |
| Warunek zakończenia sukcesem | Informacje o meczu zostały wyświetlone. |
| Stan końcowy - niepowodzenie | Informacje o meczu nie zostały wyświetlone. |
| Główni aktorzy | Kibic, dziennikarz sportowy. |
| Aktorzy współuczestniczący | - |
| Wywołanie | Użytkownik wybiera interesujący go mecz. |
| Include | - |
| Extend | - |
| Główny przepływ | 1. System pobiera szczegółowe dane o meczu z bazy danych. <br> 2. System wyświetla informacje przedmeczowe, takie jak: drużyny, data, godzina rozpoczęcia, stadion, oraz aktualny status (przed meczem, w trakcie, zakończony). <br> 3. W trakcie meczu system wyświetla aktualne wydarzenia w czasie rzeczywistym, takie jak: gole, asysty, żółte i czerwone kartki, zmiany zawodników oraz czas meczu. <br> 4. Użytkownik ma możliwość przeglądania dodatkowych informacji, takich jak skład drużyn, statystyki (np. posiadanie piłki, liczba strzałów), i ranking zawodników. <br> 5. Po zakończeniu meczu system wyświetla podsumowanie, w tym końcowy wynik, strzelców goli, i kluczowe wydarzenia. |
| Rozszerzenia | 1.1 System wyświetla komunikat o błędzie, jeśli dane meczu nie mogą zostać pobrane z bazy danych. |


## Zarządzanie profilem

| Nazwa przypadku użycia | Zarządzanie profilem |
|--|--|
| Cel | Skonfigurowanie konta użytkownika. |
| Warunki wstępne             | Użytkownik musi być zalogowany                                            |
| Warunek zakończenia sukcesem| Użytkownikowi udało się poprawnie skonfigurować profil                    |
| Aktorzy współuczestniczący  | -                                                                         |
| Wywołanie                   | Użytkownik wybiera zakładkę Ulubione                                    |
| Include                     | -                                                                         |
| Extend                      | Przeglądanie informacji o klubie                                        |
| Główny przepływ             | 1. System wczytuje listę ulubionych klubów użytkownika <br> 2. System wyświetla listę ulubionych klubów |
| Rozszerzenia                | 2.1 System wyświetla komunikat o błędzie, jeśli wystąpił problem z wczytaniem ulubionych klubów |

## Przeglądanie informacji o klubie

| Nazwa przypadku użycia      | Przeglądanie informacji o klubie                                        |
|-----------------------------|--------------------------------------------------------------------------|
| Cel                         | Wyświetlenie informacji o klubie                                        |
| Warunki wstępne             | Użytkownik musi być zalogowany                                          |
| Warunek zakończenia sukcesem| Informacje o klubie zostały wyświetlone                                 |
| Stan końcowy - niepowodzenie| Informacje o klubie nie zostały wyświetlone                             |
| Główni aktorzy              | Kibic, dziennikarz sportowy                                             |
| Aktorzy współuczestniczący  | -                                                                        |
| Wywołanie                   | Użytkownik wybiera klub                                                 |
| Include                     | -                                                                        |
| Extend                      | Przeglądanie najważniejszych informacji o meczu, Przeglądanie danych piłkarza |
| Główny przepływ             | 1. System pobiera dane dotyczące wybranego klubu z bazy danych <br> 2. Wyświetlenie podstawowych informacji: nazwa, logo, rok założenia, stadion, trener <br> 3. Wyświetlenie statystyk klubu: mecze, zwycięstwa, remisy, porażki, bilans bramek <br> 4. Lista nadchodzących meczów <br> 5. Lista zawodników z imieniem, nazwiskiem, zdjęciem |
| Rozszerzenia                | 1.1 Komunikat o błędzie, jeśli dane nie mogą zostać pobrane             |

## Przeglądanie lig

| Nazwa przypadku użycia      | Przeglądanie lig                                                         |
|-----------------------------|--------------------------------------------------------------------------|
| Cel                         | Wyświetlenie informacji o lidze                                         |
| Warunki wstępne             | Użytkownik musi być zalogowany                                          |
| Warunek zakończenia sukcesem| Informacje o lidze zostały wyświetlone                                  |
| Stan końcowy - niepowodzenie| Informacje o lidze nie zostały wyświetlone                              |
| Główni aktorzy              | Kibic, dziennikarz sportowy                                             |
| Aktorzy współuczestniczący  | -                                                                        |
| Wywołanie                   | Użytkownik wybiera zakładkę Ligi                                        |
| Include                     | -                                                                        |
| Extend                      | Przeglądanie najważniejszych informacji o meczu, Przeglądanie informacji o klubie |
| Główny przepływ             | 1. System pobiera listę dostępnych lig z bazy danych <br> 2. Wyświetlenie listy lig <br> 3. Użytkownik wybiera konkretną ligę <br> 4. System pobiera szczegóły ligi <br> 5. Wyświetlenie szczegółowych informacji o lidze |
| Rozszerzenia                | 1.1 Komunikat o błędzie, jeśli lista lig nie może zostać pobrana <br> 4.1 Komunikat o błędzie, jeśli szczegóły ligi nie zostały pobrane <br> 5.1 Użytkownik dodaje wybrane kluby z ligi do ulubionych <br> 5.2 System wyświetla puste pola, jeśli dane ligi są niekompletne |

## Przeglądanie najważniejszych informacji o meczu

| Nazwa przypadku użycia      | Przeglądanie najważniejszych informacji o meczu                         |
|-----------------------------|--------------------------------------------------------------------------|
| Cel                         | Wyświetlenie aktualnych wydarzeń w meczu                                |
| Warunki wstępne             | Użytkownik musi być zalogowany                                          |
| Warunek zakończenia sukcesem| Informacje o meczu zostały wyświetlone                                  |
| Stan końcowy - niepowodzenie| Informacje o meczu nie zostały wyświetlone                              |
| Główni aktorzy              | Kibic, dziennikarz sportowy                                             |
| Aktorzy współuczestniczący  | -                                                                        |
| Wywołanie                   | Użytkownik wybiera interesujący go mecz                                 |
| Include                     | -                                                                        |
| Extend                      | -                                                                        |
| Główny przepływ             | 1. System pobiera dane o meczu <br> 2. Wyświetlenie informacji przedmeczowych: drużyny, data, godzina, stadion, status <br> 3. Wyświetlenie wydarzeń meczu na żywo: gole, kartki, zmiany <br> 4. Możliwość przeglądania dodatkowych informacji: skład, statystyki, ranking <br> 5. Po meczu podsumowanie: wynik, gole, kluczowe wydarzenia |
| Rozszerzenia                | 1.1 Komunikat o błędzie, jeśli dane meczu nie mogą zostać pobrane       |

## Zarejestruj się 

| Nazwa przypadku użycia | Zarejestruj się |
|-------------------------|-----------------|
| Cel | Stworzenie nowego użytkownika Kibic. |
| Warunki wstępne | Konto o podanym e-mailu nieistnieje. |
| Warunek zakończenia sukcesem | Konto zostało utworzone. |
| Stan końcowy - niepowodzenie | Konto nie zostało utworzone. |
| Główni aktorzy | Kibic |
| Aktorzy współuczestniczący | - |
| Wywołanie | Wybranie opcji *Zarejestruj się*. |
| Include | - |
| Extend | - |
| Główny przepływ | 1. Wyświetlenie formularza rejestracyjnego. <br> 2. Wprowadzenie e-maila. <br> 3. Wprowadzenie hasła. <br> 4. Wprowadzenie ponownie hasła. <br> 5. Zatwierdzenie przez użytkownika wprowadzonych danych do weryfikacji. <br> 6. Pomyślne utworzenie nowego użytkownika. |
| Rozszerzenia | 6.1 Utworzenie nowego użytkownika nie powiodło się. |

## Zarządzanie profilem 

| Nazwa przypadku użycia | Zarządzanie profilem |
|-------------------------|----------------------|
| Cel | Skonfigurowanie konta użytkownika. |
| Warunki wstępne | Użytkownik musi być zalogowany. |
| Warunek zakończenia sukcesem | Użytkownikowi udało się poprawnie skonfigurować profil. |
| Stan końcowy - niepowodzenie | Użytkownikowi nie udało się poprawnie skonfigurować profilu. |
| Główni aktorzy | Kibic, dziennikarz sportowy, administrator. |
| Aktorzy współuczestniczący | - |
| Wywołanie | Użytkownik wybiera opcję *Ustawienia konta*. |
| Include | - |
| Extend | - |
| Główny przepływ | 1. Użytkownik wybiera tryb jasny lub ciemny dla aplikacji. <br> 2. Użytkownik ustawia format walutowy dla kursów bukmacherskich. <br> 3. Użytkownik włącza lub wyłącza wyświetlanie kursów bukmacherskich. <br> 4. Użytkownik konfiguruje powiadomienia, w tym: rozpoczęcie meczu ulubionej drużyny, bramki, czerwone kartki, koniec meczu. <br> 5. Użytkownik zatwierdza wprowadzone zmiany. |
| Rozszerzenia | 1.1 System wyświetla komunikat o błędzie, jeśli nie udało się ustawić kolorystyki aplikacji. <br> 2.1 System wyświetla komunikat o błędzie, jeśli nie udało się ustawić formatu walutowego. <br> 3.1 System wyświetla komunikat o błędzie, jeśli nie udało się włączyć lub wyłączyć wyświetlania kursów bukmacherskich. <br> 4.1 System wyświetla komunikat o błędzie, jeśli nie udało się skonfigurować powiadomień. |

## Tworzenie kont dziennikarzy 

| Nazwa przypadku użycia | Tworzenie kont dziennikarzy |
|-------------------------|-----------------------------|
| Cel | Utworzenie w systemie nowego konta Dziennikarz sportowy. |
| Warunki wstępne | - |
| Warunek zakończenia sukcesem | Konto zostało utworzone. |
| Stan końcowy - niepowodzenie | Konto nie zostało utworzone. |
| Główni aktorzy | Administrator. |
| Aktorzy współuczestniczący | - |
| Wywołanie | Administrator wybrał opcję stworzenia konta dziennikarza sportowego. |
| Include | - |
| Extend | - |
| Główny przepływ | 1. System wyświetla formularz rejestracyjny dla konta dziennikarza sportowego. <br> 2. Administrator wprowadza e-mail i hasło. <br> 3. Administrator zatwierdza wprowadzone dane, klikając przycisk *Zarejestruj użytkownika*. <br> 4. System waliduje poprawność danych (np. format e-maila, długość hasła). <br> 5. System tworzy nowe konto w bazie danych i przypisuje do niego rolę Dziennikarz sportowy. <br> 6. Wyświetl komunikat o utworzeniu nowego konta dziennikarza. |
| Rozszerzenia | 5.1 Utworzenie nowego użytkownika nie powiodło się. |

## Moderowanie artykułów prasowych 

| Nazwa przypadku użycia | Moderowanie artykułów prasowych |
|-------------------------|----------------------------------|
| Cel | Edycja lub usunięcie artykułu w przypadku niedozwolonych treści w artykule prasowym. |
| Warunki wstępne | Administrator musi być zalogowany. |
| Warunek zakończenia sukcesem | Artykuł został poprawnie zmodyfikowany/usunięty. |
| Stan końcowy - niepowodzenie | Artykuł nie został poprawnie zmodyfikowany/usunięty. |
| Główni aktorzy | Administrator, Dziennikarz sportowy |
| Aktorzy współuczestniczący | - |
| Wywołanie | Aktor wybiera opcję edytuj/usuń artykuł. |
| Include | - |
| Extend | - |
| Główny przepływ | 1. Użytkownik wybiera artykuł, który chce edytować lub usunąć. <br> 2. Użytkownik wybiera jedną z opcji: edycja lub usunięcie artykułu. <br> 3. Użytkownik edytuje wskazane fragmenty tekstu artykułu lub potwierdza decyzję o usunięciu całego artykułu. <br> 4. Użytkownik zatwierdza wprowadzone zmiany lub usunięcie artykułu. |
| Rozszerzenia | 4.1 System wyświetla komunikat o błędzie, jeśli nie udało się poprawnie zedytować lub usunąć artykułu. |

## Tworzenie artykułów prasowych 

| Nazwa przypadku użycia | Tworzenie artykułów prasowych |
|-------------------------|-------------------------------|
| Cel | Stworzenie artykułu prasowego napisanego przez dziennikarza sportowego. |
| Warunki wstępne | Dziennikarz sportowy musi być zalogowany. |
| Warunek zakończenia sukcesem | Artykuł został opublikowany. |
| Stan końcowy - niepowodzenie | Artykuł nie został opublikowany. |
| Główni aktorzy | Dziennikarz sportowy. |
| Aktorzy współuczestniczący | - |
| Wywołanie | Dziennikarz sportowy wybiera opcję *Stwórz artykuł*. |
| Include | - |
| Extend | - |
| Główny przepływ | 1. Wyświetlenie formularza do stworzenia artykułu. <br> 2. Wprowadzenie tytułu artykułu. <br> 3. Wprowadzenie kategorii artykułu. <br> 4. Wprowadzenie treści artykułu. <br> 5. Zatwierdzenie artykułu do opublikowania. <br> 6. Opublikowanie artykułu. |
| Rozszerzenia | 6.1 Artykuł nie został opublikowany. |

## Dostarczanie informacji o ligach 

| Nazwa przypadku użycia | Dostarczanie informacji o ligach |
|-------------------------|-------------------------------|
| Cel | Zdobycie informacji o ligach od zaprzyjaźnionego dostawcy API. |
| Warunki wstępne | Dostawca API posiada potrzebne informacje o lidze. |
| Warunek zakończenia sukcesem | Informacje o lidze zostały pobrane. |
| Stan końcowy - niepowodzenie | Informacje o lidze nie zostały pobrane. |
| Główni aktorzy | Dostawca API |
| Aktorzy współuczestniczący | - |
| Wywołanie | Serwer automatycznie wysyła żądanie do dostawcy API w ustalonych odstępach czasu. |
| Include | - |
| Extend | - |
| Główny przepływ | 1. Dostawca API przetwarza żądanie i zwraca dane o ligach w odpowiedzi. <br> 2. Serwer odbiera dane o ligach i zapisuje je w swojej bazie danych. |
| Rozszerzenia | 2.1 System wyświetla log błędu, jeśli pobrane dane są niekompletne lub niepoprawne. <br> 2.2 System ponawia próbę żądania, jeśli nie udało się odebrać danych z API. |

## Dostarczanie informacji o meczu 

| Nazwa przypadku użycia | Dostarczanie informacji o meczu |
|-------------------------|-------------------------------|
| Cel | Zdobycie informacji o meczu od zaprzyjaźnionego dostawcy API. |
| Warunki wstępne | Dostawca API posiada potrzebne informacje o meczu. |
| Warunek zakończenia sukcesem | Informacje o meczu zostały pobrane. |
| Stan końcowy - niepowodzenie | Informacje o meczu nie zostały pobrane. |
| Główni aktorzy | Dostawca API |
| Aktorzy współuczestniczący | - |
| Wywołanie | Serwer automatycznie wysyła żądanie do dostawcy API w ustalonych odstępach czasu. |
| Include | - |
| Extend | - |
| Główny przepływ | 1. Dostawca API przetwarza żądanie i zwraca dane o meczu w odpowiedzi. <br> 2. Serwer odbiera dane o meczu i zapisuje je w swojej bazie danych. |
| Rozszerzenia | 2.1 System wyświetla log błędu, jeśli pobrane dane są niekompletne lub niepoprawne. <br> 2.2 System ponawia próbę żądania, jeśli nie udało się odebrać danych z API. |

## Dostarczanie informacji o piłkarzach 

| Nazwa przypadku użycia | Dostarczanie informacji o piłkarzach |
|-------------------------|-----------------------------------|
| Cel | Zdobycie informacji o piłkarzu od zaprzyjaźnionego dostawcy API. |
| Warunki wstępne | Dostawca API posiada potrzebne informacje o piłkarzu. |
| Warunek zakończenia sukcesem | Informacje o piłkarzu zostały pobrane. |
| Stan końcowy - niepowodzenie | Informacje o piłkarzu nie zostały pobrane. |
| Główni aktorzy | Dostawca API |
| Aktorzy współuczestniczący | - |
| Wywołanie | Serwer automatycznie wysyła żądanie do dostawcy API w ustalonych odstępach czasu. |
| Include | - |
| Extend | - |
| Główny przepływ | 1. Dostawca API przetwarza żądanie i zwraca dane o piłkarzach w odpowiedzi. <br> 2. Serwer odbiera dane o piłkarzach i zapisuje je w swojej bazie danych. |
| Rozszerzenia | 2.1 System wyświetla log błędu, jeśli pobrane dane są niekompletne lub niepoprawne. <br> 2.2 System ponawia próbę żądania, jeśli nie udało się odebrać danych z API. |

## Dostarczanie informacji o klubach 

| Nazwa przypadku użycia | Dostarczanie informacji o klubach |
|-------------------------|----------------------------------|
| Cel | Zdobycie informacji o klubie od zaprzyjaźnionego dostawcy API. |
| Warunki wstępne | Dostawca API posiada potrzebne informacje o klubie. |
| Warunek zakończenia sukcesem | Informacje o klubie zostały pobrane. |
| Stan końcowy - niepowodzenie | Informacje o klubie nie zostały pobrane. |
| Główni aktorzy | Dostawca API |
| Aktorzy współuczestniczący | - |
| Wywołanie | Serwer automatycznie wysyła żądanie do dostawcy API w ustalonych odstępach czasu. |
| Include | - |
| Extend | - |
| Główny przepływ | 1. Dostawca API przetwarza żądanie i zwraca dane o klubach w odpowiedzi. <br> 2. Serwer odbiera dane o klubach i zapisuje je w swojej bazie danych. |
| Rozszerzenia | 2.1 System wyświetla log błędu, jeśli pobrane dane są niekompletne lub niepoprawne. <br> 2.2 System ponawia próbę żądania, jeśli nie udało się odebrać danych z API. |

## Zaloguj się 

| Nazwa przypadku użycia | Zaloguj się |
|-------------------------|-------------|
| Cel | Zalogowanie się użytkownika do systemu. |
| Warunki wstępne | - |
| Warunek zakończenia sukcesem | Użytkownik się zalogował. |
| Stan końcowy - niepowodzenie | Użytkownik się nie zalogował. |
| Główni aktorzy | Kibic, dziennikarz sportowy, administrator. |
| Aktorzy współuczestniczący | - |
| Wywołanie | Użytkownik wybrał opcję *Zaloguj się* w aplikacji. |
| Include | - |
| Extend | Przypomnij hasło |
| Główny przepływ | 1. Wyświetlenie formularza logowania do systemu. <br> 2. Wprowadzenie e-maila. <br> 3. Wprowadzenie hasła. <br> 4. Zatwierdzenie danych. <br> 5. Weryfikacja danych przez serwer. <br> 6. Zalogowanie użytkownika do systemu. |
| Rozszerzenia | 5.1 Nie udało się zalogować użytkownika do systemu. |

## Przypomnij hasło 

| Nazwa przypadku użycia | Przypomnij hasło |
|-------------------------|-------------------|
| Cel | Zmiana hasła na nowe przez użytkownika w przypadku zapomnienia. |
| Warunki wstępne | - |
| Warunek zakończenia sukcesem | Użytkownik zmienił hasło. |
| Stan końcowy - niepowodzenie | Użytkownikowi nie udało się zmienić hasła. |
| Główni aktorzy | Kibic, dziennikarz sportowy, administrator. |
| Aktorzy współuczestniczący | - |
| Wywołanie | Użytkownik wybrał opcję *Przypomnij hasło*. |
| Include | - |
| Extend | - |
| Główny przepływ | 1. Wyświetlenie formularza zmiany hasła. <br> 2. Wprowadzenie e-maila. <br> 3. Zatwierdzenie e-maila przez użytkownika. <br> 4. Wysłanie wiadomości przez serwer na pocztę elektroniczną podaną przez użytkownika. <br> 5. Użytkownik wszedł w hiperłącze przesłane w wiadomości mailowej. <br> 6. Wprowadzenie nowego hasła. <br> 7. Ponowne wprowadzenie nowego hasła. <br> 8. Zatwierdzenie wprowadzonych haseł. <br> 9. Zmiana hasła. |
| Rozszerzenia | 9.1 Nie udało się zmienić hasła. |

## Przeglądanie danych piłkarza 

| Nazwa przypadku użycia | Przeglądanie danych piłkarza |
|-------------------------|-----------------------------|
| Cel | Wyświetlenie informacji o piłkarzu. |
| Warunki wstępne | Użytkownik musi być zalogowany. |
| Warunek zakończenia sukcesem | Udało się wyświetlić informacje o piłkarzu. |
| Stan końcowy - niepowodzenie | Nie udało się wyświetlić informacji o piłkarzu. |
| Główni aktorzy | Kibic, dziennikarz sportowy. |
| Aktorzy współuczestniczący | - |
| Wywołanie | Użytkownik wybrał z poziomu klubu piłkarza. |
| Include | - |
| Extend | - |
| Główny przepływ | 1. System pobiera dane zawodnika z bazy danych. <br> 2. System wyświetla szczegółowe informacje o piłkarzu, takie jak: imię, nazwisko, wiek, narodowość, pozycja na boisku, aktualny klub, liczba rozegranych meczów, gole, asysty, żółte i czerwone kartki w bieżącym sezonie. |
| Rozszerzenia | 1.1 System nie może pobrać danych zawodnika. |
