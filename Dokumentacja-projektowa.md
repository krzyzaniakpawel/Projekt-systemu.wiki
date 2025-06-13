# 5. Użytkownicy

## 5.1. Administratorzy (kluczowy) [implementacja w drugim etapie]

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

## 5.3. Dziennikarze sportowi [implementacja w drugim etapie]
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

## Przeglądanie artykułów prasowych [implementacja w drugim etapie]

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

![Diagram czynności-Przeglądanie artykułów prasowych drawio](https://github.com/user-attachments/assets/d02d268e-d914-4a3a-9ca5-7f709076352f)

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

![Diagram czynności-Przeglądanie ulubionych klubów drawio](https://github.com/user-attachments/assets/f55a711d-8801-4e13-a4a4-20515fd8d10e)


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

![Diagram czynności-Przeglądanie informacji o klubie drawio](https://github.com/user-attachments/assets/ae03b951-c0df-4b3e-a234-b6a56d024e71)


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

![Diagram czynności-Przeglądanie lig drawio](https://github.com/user-attachments/assets/43355ec1-f518-4f57-b580-32ac1d8f3c09)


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

![Diagram czynności-Przeglądanie najważniejszych informacji o meczu drawio](https://github.com/user-attachments/assets/869ecbfa-321f-4348-93ef-8c15ed4c51ab)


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

![Diagram czynności-Zarejestruj się drawio](https://github.com/user-attachments/assets/46d46ecd-d42c-4774-85bc-e7715ae37578)


## Zarządzanie profilem [implementacja w drugim etapie] 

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

![Diagram czynności-Zarządzanie profilem drawio](https://github.com/user-attachments/assets/d496d0cd-dce8-4546-a103-2ae8faef502c)


## Tworzenie kont dziennikarzy [implementacja w drugim etapie]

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

![Diagram czynności-Tworzenie kont dziennikarzy drawio](https://github.com/user-attachments/assets/0c239d62-89c6-4155-998f-b5dce5a3f873)


## Moderowanie artykułów prasowych [implementacja w drugim etapie]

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

![Diagram czynności-Moderowanie artykułów prasowych drawio](https://github.com/user-attachments/assets/c30f25be-498c-4ef5-bad0-62ea291d8232)


## Tworzenie artykułów prasowych [implementacja w drugim etapie]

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

![Diagram czynności-Tworzenie artykułów prasowych drawio](https://github.com/user-attachments/assets/fe161b97-dffa-4519-b0fc-9b795b82ba99)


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

![Diagram czynności-Dostarczanie informacji o ligach drawio](https://github.com/user-attachments/assets/2e39c44f-79b8-47bf-9018-4155c4ac137e)


## Dostarczanie informacji o meczu [implementacja w drugim etapie]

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

![Diagram czynności-Dostarczanie informacji o meczu drawio](https://github.com/user-attachments/assets/09cfafc6-d589-46a5-8992-d97b84ffd1af)

## Dostarczanie informacji o piłkarzach [implementacja w drugim etapie]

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

![Diagram czynności-Dostarczanie informacji o piłkarzach drawio](https://github.com/user-attachments/assets/322d461d-4883-41a9-b124-1b96c849080d)

## Dostarczanie informacji o klubach [implementacja w drugim etapie]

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

![Diagram czynności-Dostarczanie informacji o klubach drawio](https://github.com/user-attachments/assets/dc046c61-a438-4e6a-9639-ac1fd4bdfb3c)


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

![Diagram czynności-Zaloguj się drawio](https://github.com/user-attachments/assets/7c34c890-1702-4d9d-bf61-795aa1bea5ba)

## Przypomnij hasło [implementacja w drugim etapie]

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

![Diagram czynności-Przypomnij hasło drawio](https://github.com/user-attachments/assets/9372bab5-e002-4779-9ff2-6d36ddadc449)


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

![Diagram czynności-Przeglądanie danych piłkarza drawio](https://github.com/user-attachments/assets/a375bf02-2b39-4f6b-bf04-363f2d82fa46)

# 8. Bazy danych

## Model koncepcyjny

Model koncepcyjny bazy danych dla aplikacji piłkarskiej zakłada istnienie powiązanych ze sobą encji odzwierciedlających strukturę świata piłki nożnej oraz funkcjonalności związane z użytkownikami aplikacji. Centralnym elementem systemu są mecze piłkarskie, które są powiązane z klubami uczestniczącymi w rozgrywkach oraz ligą, w ramach której się odbywają. Każdy mecz zawiera szczegóły takie jak liczba zdobytych bramek, posiadanie piłki, sytuacje bramkowe, rzuty rożne, rzuty wolne, rzuty karne, spalone, faule i podania. Kluby piłkarskie są przypisane do konkretnych lig i posiadają swoje kadry zawodników, z których każdy ma przypisane dane osobowe, pozycję na boisku oraz indywidualne statystyki sezonowe. Dodatkowo system uwzględnia użytkowników, którzy mogą tworzyć konta, logować się oraz śledzić wyniki i statystyki. Dane użytkowników są bezpiecznie przechowywane, a każdy z nich ma możliwość dodawania wybranych klubów do listy ulubionych, co umożliwia szybki dostęp do informacji o interesujących ich zespołach.

## Model fizyczny

![Relational_1](https://github.com/user-attachments/assets/d34e750f-201d-4ef6-b376-c1ffcb65f0a8)

## Model logiczny

![Logical](https://github.com/user-attachments/assets/7321e4cd-39b9-401c-81ba-702d2c9a082b)

# 9. Diagram klas

![diagram-klas](https://github.com/user-attachments/assets/ee5d9136-3a88-4db2-a0bb-ae65d8b90f86)

<!---![](https://www.mermaidchart.com/raw/d90fb030-8bd3-41ae-a8bb-943805cc8250?theme=light&version=v0.1&format=svg)-->

# 10. Diagram sekwencji

## Gość

![](https://www.mermaidchart.com/raw/bcd07ba3-b5de-4149-9cf7-958f04d933b4?theme=light&version=v0.1&format=svg)

## Kibic

![](https://www.mermaidchart.com/raw/590c88ee-24b8-4343-bf61-9e35c7909427?theme=light&version=v0.1&format=svg)

## Dziennikarz

![Untitled diagram-2025-04-17-174334](https://github.com/user-attachments/assets/070c255c-4b6c-4b5f-9dde-8b782d9c3d7a)

## Administrator

![Untitled diagram-2025-04-17-174246](https://github.com/user-attachments/assets/cb5659f8-e311-42af-8c71-d44cd7b2c6bd)


# 11. Diagramy stanów

## Użytkownik

![diagram-stanow-2-Użytkownik drawio](https://github.com/user-attachments/assets/f736b207-3928-40af-aaf6-ea9416a12cbf)

## Artykuł prasowy

![diagram-stanow-2-Artykuł Prasowy drawio](https://github.com/user-attachments/assets/c68137ab-19c5-4e7a-a496-a9a7ed9cb92e)

# 12. Diagram wdrożeń

![diagram-wdrozen](https://github.com/user-attachments/assets/a9a73555-a77b-4bd5-a470-84db320168a5)

# Diagram komponentów

![diagram-komponentow](https://github.com/user-attachments/assets/7b50c7fe-9747-4d30-a6c5-7bc2b38cbf9e)

# 13. Testowanie

## Dodanie klubu do ulubionych

**Cel testu**: Sprawdzenie, czy użytkownik może dodać klub do zakładki „Ulubione” i czy
powiadomienia dla tego klubu są aktywowane.

Szczegóły testu:
- Warunki wstępne:
  - Użytkownik musi być zalogowany.
  - Klub musi istnieć w systemie (np. FC Barcelona).
- Kroki testowe:
  - Zaloguj się na konto użytkownika.
  - Przejdź do informacji o wybranym klubie (np. z listy klubów w lidze).
  - Kliknij przycisk „Dodaj do ulubionych”.
  - Sprawdź, czy klub został dodany do zakładki „Ulubione”.
  - Włącz powiadomienia dla tego klubu.
  - Zweryfikuj, czy system wyświetla odpowiedni komunikat o aktywacji
powiadomień.
- Oczekiwany wynik:
  - Klub jest widoczny w zakładce „Ulubione”.
  - Powiadomienia dla wybranego klubu są aktywowane.

## Przeglądanie szczegółów ligi

**Cel testu**: Zweryfikowanie, czy użytkownik może przeglądać szczegóły wybranej ligi (np.
Premier League).

Szczegóły testu:
- Warunki wstępne:
  - Użytkownik musi być zalogowany.
  - W bazie danych muszą istnieć informacje o ligach.
- Kroki testowe:
  1. Zaloguj się na konto użytkownika.
  2. Przejdź do zakładki „Ligi”.
  3. Wybierz dowolną ligę z listy (np. Premier League).
  4. Sprawdź, czy aplikacja wyświetla szczegóły ligi, takie jak:
  5. Aktualna tabela ligowa.
  6. Terminarz nadchodzących meczów.
  7. Statystyki drużynowe (punkty, wygrane, bilans bramkowy).
- Oczekiwany wynik:
  - Szczegóły ligi są wyświetlane prawidłowo.
  - Brak komunikatów błędu podczas ładowania danych.


# Bezpieczeństwo

W aplikacji internetowej zaprojektowano szereg mechanizmów mających na celu zapewnienie bezpieczeństwa danych użytkowników oraz całego systemu. Poniżej przedstawiono kluczowe elementy:

## Szyfrowanie haseł
Wszystkie hasła użytkowników są przechowywane w bazie danych w postaci zaszyfrowanej z użyciem funkcji haszującej. Dzięki temu nie ma możliwości ich bezpośredniego odzyskania – podczas logowania porównywane są jedynie hasze haseł.

## Ochrona danych wrażliwych [implementacja w drugim etapie]
Dane wrażliwe, takie jak informacje o kontach użytkowników czy role administracyjne, są dostępne wyłącznie dla uprawnionych użytkowników zgodnie z zasadami **RBAC (Role-Based Access Control)**.

## HTTPS (SSL/TLS)
Cała komunikacja między użytkownikiem a serwerem odbywa się przez szyfrowane połączenie HTTPS, zabezpieczone certyfikatem SSL (np. Let's Encrypt). Gwarantuje to poufność i integralność przesyłanych danych.

## Autoryzacja i uwierzytelnianie
- Proces rejestracji obejmuje dokładną walidację danych wejściowych po stronie serwera.
- Mechanizmy uwierzytelniania zapewniają, że tylko zarejestrowani i zalogowani użytkownicy mają dostęp do zasobów aplikacji.

## Uprawnienia i kontrola dostępu [implementacja w drugim etapie]
- Panel administracyjny jest dostępny wyłącznie dla kont z przypisaną odpowiednią rolą.
- Logika serwera uniemożliwia użytkownikom edycję danych innych użytkowników lub dostęp do niedozwolonych zasobów.


# Architektura

Aplikacja została zaprojektowana w oparciu o wzorzec Widok-Kontroler, który jest domyślnie wspierany przez framework Laravel. Logika aplikacji została podzielona na dwie główne warstwy:

- Kontroler – warstwa pośrednicząca pomiędzy widokami a modelami. Odpowiada za przetwarzanie żądań użytkownika, pobieranie danych z modelu i przekazywanie ich do widoku.

- Widok – odpowiada za prezentację danych użytkownikowi. Wykorzystano blade templates w Laravelu do tworzenia szablonów HTML.


# Kod SQL

<details>
<summary>Skrypt SQL tworzący bazę danych dla aplikacji GolInfo.</summary>

```sql
--------------------------------------------------------
--  File created - wtorek-czerwca-10-2025   
--------------------------------------------------------
--------------------------------------------------------
--  DDL for Table USERS
--------------------------------------------------------

  CREATE TABLE "USERS" 
   (	"ID" NUMBER(19,0) NOT NULL ENABLE, 
	"NAME" VARCHAR2(255) NOT NULL ENABLE, 
	"EMAIL" VARCHAR2(255) NOT NULL ENABLE, 
	"EMAIL_VERIFIED_AT" TIMESTAMP (6), 
	"PASSWORD" VARCHAR2(255) NOT NULL ENABLE, 
	"REMEMBER_TOKEN" VARCHAR2(100), 
	"CREATED_AT" TIMESTAMP (6), 
	"UPDATED_AT" TIMESTAMP (6), 
	 CONSTRAINT "USERS_ID_PK" PRIMARY KEY ("ID")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"  ENABLE, 
	 CONSTRAINT "USERS_EMAIL_UK" UNIQUE ("EMAIL")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"  ENABLE
   ) SEGMENT CREATION IMMEDIATE 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"
--------------------------------------------------------
--  DDL for Table SESSIONS
--------------------------------------------------------

  CREATE TABLE "SESSIONS" 
   (	"ID" VARCHAR2(255) NOT NULL ENABLE, 
	"USER_ID" NUMBER(19,0), 
	"IP_ADDRESS" VARCHAR2(45), 
	"USER_AGENT" CLOB, 
	"PAYLOAD" CLOB NOT NULL ENABLE, 
	"LAST_ACTIVITY" NUMBER(10,0) NOT NULL ENABLE, 
	 CONSTRAINT "SESSIONS_ID_PK" PRIMARY KEY ("ID")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"  ENABLE
   ) SEGMENT CREATION IMMEDIATE 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS" 
 LOB ("USER_AGENT") STORE AS BASICFILE (
  TABLESPACE "USERS" ENABLE STORAGE IN ROW CHUNK 8192 RETENTION 
  NOCACHE LOGGING 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)) 
 LOB ("PAYLOAD") STORE AS BASICFILE (
  TABLESPACE "USERS" ENABLE STORAGE IN ROW CHUNK 8192 RETENTION 
  NOCACHE LOGGING 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT))
--------------------------------------------------------
--  DDL for Table PRESSARTICLES
--------------------------------------------------------

  CREATE TABLE "PRESSARTICLES" 
   (	"ID_ARTICLE" NUMBER, 
	"TITLE" VARCHAR2(255) NOT NULL ENABLE, 
	"PHOTO" BLOB, 
	"CATEGORY" VARCHAR2(100) NOT NULL ENABLE, 
	"CONTENT" CLOB NOT NULL ENABLE, 
	"PUBLICATION_DATE" DATE NOT NULL ENABLE, 
	"USER_ID" NUMBER NOT NULL ENABLE, 
	 PRIMARY KEY ("ID_ARTICLE")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"  ENABLE
   ) SEGMENT CREATION IMMEDIATE 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS" 
 LOB ("PHOTO") STORE AS BASICFILE (
  TABLESPACE "USERS" ENABLE STORAGE IN ROW CHUNK 8192 RETENTION 
  NOCACHE LOGGING 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)) 
 LOB ("CONTENT") STORE AS BASICFILE (
  TABLESPACE "USERS" ENABLE STORAGE IN ROW CHUNK 8192 RETENTION 
  NOCACHE LOGGING 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT))
--------------------------------------------------------
--  DDL for Table PLAYERSCLUBS
--------------------------------------------------------

  CREATE TABLE "PLAYERSCLUBS" 
   (	"PLAYER_CLUB_ID" NUMBER, 
	"PLAYER_ID" NUMBER NOT NULL ENABLE, 
	"CLUB_ID_LEAGUE" NUMBER NOT NULL ENABLE, 
	"NUMBER_OF_MATCHES_PLAYED" NUMBER, 
	"GOALS" NUMBER, 
	"ASSISTS" NUMBER, 
	"YELLOW_CARDS" NUMBER, 
	"RED_CARDS" NUMBER, 
	 PRIMARY KEY ("PLAYER_CLUB_ID")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"  ENABLE, 
	 FOREIGN KEY ("PLAYER_ID")
	  REFERENCES "PLAYERS" ("PLAYER_ID") ENABLE, 
	 FOREIGN KEY ("CLUB_ID_LEAGUE")
	  REFERENCES "CLUBSLEAGUES" ("CLUB_ID_LEAGUE") ENABLE
   ) SEGMENT CREATION IMMEDIATE 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"
--------------------------------------------------------
--  DDL for Table PLAYERS
--------------------------------------------------------

  CREATE TABLE "PLAYERS" 
   (	"PLAYER_ID" NUMBER, 
	"NAME" VARCHAR2(100) NOT NULL ENABLE, 
	"SURNAME" VARCHAR2(100) NOT NULL ENABLE, 
	"AGE" NUMBER, 
	"NATIONALITY" VARCHAR2(100), 
	"POSITION" VARCHAR2(50), 
	"PHOTO" BLOB, 
	"YEAR_OF_PLAY" NUMBER(4,0) NOT NULL ENABLE, 
	 PRIMARY KEY ("PLAYER_ID")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"  ENABLE
   ) SEGMENT CREATION IMMEDIATE 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS" 
 LOB ("PHOTO") STORE AS BASICFILE (
  TABLESPACE "USERS" ENABLE STORAGE IN ROW CHUNK 8192 RETENTION 
  NOCACHE LOGGING 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT))
--------------------------------------------------------
--  DDL for Table PASSWORD_RESET_TOKENS
--------------------------------------------------------

  CREATE TABLE "PASSWORD_RESET_TOKENS" 
   (	"EMAIL" VARCHAR2(255) NOT NULL ENABLE, 
	"TOKEN" VARCHAR2(255) NOT NULL ENABLE, 
	"CREATED_AT" TIMESTAMP (6), 
	 CONSTRAINT "PASSWORD_RESET_TOKENS_EMAIL_PK" PRIMARY KEY ("EMAIL")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS NOCOMPRESS LOGGING
  TABLESPACE "USERS"  ENABLE
   ) SEGMENT CREATION DEFERRED 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  TABLESPACE "USERS"
--------------------------------------------------------
--  DDL for Table MIGRATIONS
--------------------------------------------------------

  CREATE TABLE "MIGRATIONS" 
   (	"ID" NUMBER(10,0) NOT NULL ENABLE, 
	"MIGRATION" VARCHAR2(255) NOT NULL ENABLE, 
	"BATCH" NUMBER(10,0) NOT NULL ENABLE, 
	 CONSTRAINT "MIGRATIONS_ID_PK" PRIMARY KEY ("ID")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"  ENABLE
   ) SEGMENT CREATION IMMEDIATE 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"
--------------------------------------------------------
--  DDL for Table MATCHES
--------------------------------------------------------

  CREATE TABLE "MATCHES" 
   (	"MATCH_ID" NUMBER, 
	"LEAGUE_ID" NUMBER NOT NULL ENABLE, 
	"CLUB_1_ID" NUMBER NOT NULL ENABLE, 
	"CLUB_2_ID" NUMBER NOT NULL ENABLE, 
	"LEVEL_OF_PLAY" VARCHAR2(10) NOT NULL ENABLE, 
	"CLUB_RESULT_1" NUMBER, 
	"CLUB_RESULT_2" NUMBER, 
	"DURATION" INTERVAL DAY (2) TO SECOND (6), 
	"CLUB_POSSESSION_1" NUMBER(5,2), 
	"CLUB_POSSESSION_2" NUMBER(5,2), 
	"CLUB_CHANCES_1" NUMBER, 
	"CLUB_CHANCES_2" NUMBER, 
	"CLUB_CORNERS_1" NUMBER, 
	"CLUB_CORNERS_2" NUMBER, 
	"CLUB_FREE_KICKS_1" NUMBER, 
	"CLUB_FREE_KICKS_2" NUMBER, 
	"CLUB_PENALTIES_1" NUMBER, 
	"CLUB_PENALTIES_2" NUMBER, 
	"CLUB_OFFSIDES_1" NUMBER, 
	"CLUB_OFFSIDES_2" NUMBER, 
	"CLUB_FOULS_1" NUMBER, 
	"CLUB_FOULS_2" NUMBER, 
	"CLUB_PASSES_1" NUMBER, 
	"CLUB_PASSES_2" NUMBER, 
	"MATCH_DATE" DATE NOT NULL ENABLE, 
	 CHECK (level_of_play IN ('Group', '1/128', '1/64', '1/32', '1/16', '1/8', '1/4', '1/2', 'Final')) ENABLE, 
	 PRIMARY KEY ("MATCH_ID")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"  ENABLE, 
	 FOREIGN KEY ("LEAGUE_ID")
	  REFERENCES "LEAGUES" ("LEAGUE_ID") ENABLE, 
	 FOREIGN KEY ("CLUB_1_ID")
	  REFERENCES "CLUBS" ("CLUB_ID") ENABLE, 
	 FOREIGN KEY ("CLUB_2_ID")
	  REFERENCES "CLUBS" ("CLUB_ID") ENABLE
   ) SEGMENT CREATION IMMEDIATE 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"
--------------------------------------------------------
--  DDL for Table LEAGUES
--------------------------------------------------------

  CREATE TABLE "LEAGUES" 
   (	"LEAGUE_ID" NUMBER, 
	"NAME" VARCHAR2(150) NOT NULL ENABLE, 
	"COUNTRY" VARCHAR2(100), 
	"LOGO" BLOB, 
	"YEAR_OF_PLAY" NUMBER(4,0) NOT NULL ENABLE, 
	 PRIMARY KEY ("LEAGUE_ID")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"  ENABLE
   ) SEGMENT CREATION IMMEDIATE 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS" 
 LOB ("LOGO") STORE AS BASICFILE (
  TABLESPACE "USERS" ENABLE STORAGE IN ROW CHUNK 8192 RETENTION 
  NOCACHE LOGGING 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT))
--------------------------------------------------------
--  DDL for Table JOBS
--------------------------------------------------------

  CREATE TABLE "JOBS" 
   (	"ID" NUMBER(19,0) NOT NULL ENABLE, 
	"QUEUE" VARCHAR2(255) NOT NULL ENABLE, 
	"PAYLOAD" CLOB NOT NULL ENABLE, 
	"ATTEMPTS" NUMBER(3,0) NOT NULL ENABLE, 
	"RESERVED_AT" NUMBER(10,0), 
	"AVAILABLE_AT" NUMBER(10,0) NOT NULL ENABLE, 
	"CREATED_AT" NUMBER(10,0) NOT NULL ENABLE, 
	 CONSTRAINT "JOBS_ID_PK" PRIMARY KEY ("ID")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS NOCOMPRESS LOGGING
  TABLESPACE "USERS"  ENABLE
   ) SEGMENT CREATION DEFERRED 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  TABLESPACE "USERS" 
 LOB ("PAYLOAD") STORE AS BASICFILE (
  TABLESPACE "USERS" ENABLE STORAGE IN ROW CHUNK 8192 RETENTION 
  NOCACHE LOGGING )
--------------------------------------------------------
--  DDL for Table JOB_BATCHES
--------------------------------------------------------

  CREATE TABLE "JOB_BATCHES" 
   (	"ID" VARCHAR2(255) NOT NULL ENABLE, 
	"NAME" VARCHAR2(255) NOT NULL ENABLE, 
	"TOTAL_JOBS" NUMBER(10,0) NOT NULL ENABLE, 
	"PENDING_JOBS" NUMBER(10,0) NOT NULL ENABLE, 
	"FAILED_JOBS" NUMBER(10,0) NOT NULL ENABLE, 
	"FAILED_JOB_IDS" CLOB NOT NULL ENABLE, 
	"OPTIONS" CLOB, 
	"CANCELLED_AT" NUMBER(10,0), 
	"CREATED_AT" NUMBER(10,0) NOT NULL ENABLE, 
	"FINISHED_AT" NUMBER(10,0), 
	 CONSTRAINT "JOB_BATCHES_ID_PK" PRIMARY KEY ("ID")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS NOCOMPRESS LOGGING
  TABLESPACE "USERS"  ENABLE
   ) SEGMENT CREATION DEFERRED 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  TABLESPACE "USERS" 
 LOB ("FAILED_JOB_IDS") STORE AS BASICFILE (
  TABLESPACE "USERS" ENABLE STORAGE IN ROW CHUNK 8192 RETENTION 
  NOCACHE LOGGING ) 
 LOB ("OPTIONS") STORE AS BASICFILE (
  TABLESPACE "USERS" ENABLE STORAGE IN ROW CHUNK 8192 RETENTION 
  NOCACHE LOGGING )
--------------------------------------------------------
--  DDL for Table GOALS
--------------------------------------------------------

  CREATE TABLE "GOALS" 
   (	"GOAL_ID" NUMBER, 
	"MATCH_ID" NUMBER NOT NULL ENABLE, 
	"CLUB_ID" NUMBER NOT NULL ENABLE, 
	"PLAYER_ID" NUMBER NOT NULL ENABLE, 
	"MINUTE" NUMBER NOT NULL ENABLE, 
	"TYPE" VARCHAR2(20) NOT NULL ENABLE, 
	 CHECK (type IN ('normal', 'own_goal', 'penalty', 'free_kick')) ENABLE, 
	 PRIMARY KEY ("GOAL_ID")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"  ENABLE, 
	 FOREIGN KEY ("MATCH_ID")
	  REFERENCES "MATCHES" ("MATCH_ID") ENABLE, 
	 FOREIGN KEY ("CLUB_ID")
	  REFERENCES "CLUBS" ("CLUB_ID") ENABLE, 
	 FOREIGN KEY ("PLAYER_ID")
	  REFERENCES "PLAYERS" ("PLAYER_ID") ENABLE
   ) SEGMENT CREATION IMMEDIATE 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"
--------------------------------------------------------
--  DDL for Table FAVOURITESCLUBS
--------------------------------------------------------

  CREATE TABLE "FAVOURITESCLUBS" 
   (	"FAVORITE_ID" NUMBER, 
	"USER_ID" NUMBER NOT NULL ENABLE, 
	"CLUB_ID" NUMBER NOT NULL ENABLE, 
	 PRIMARY KEY ("FAVORITE_ID")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"  ENABLE, 
	 FOREIGN KEY ("USER_ID")
	  REFERENCES "USERS" ("ID") ENABLE, 
	 FOREIGN KEY ("CLUB_ID")
	  REFERENCES "CLUBS" ("CLUB_ID") ENABLE
   ) SEGMENT CREATION IMMEDIATE 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"
--------------------------------------------------------
--  DDL for Table FAILED_JOBS
--------------------------------------------------------

  CREATE TABLE "FAILED_JOBS" 
   (	"ID" NUMBER(19,0) NOT NULL ENABLE, 
	"UUID" VARCHAR2(255) NOT NULL ENABLE, 
	"CONNECTION" CLOB NOT NULL ENABLE, 
	"QUEUE" CLOB NOT NULL ENABLE, 
	"PAYLOAD" CLOB NOT NULL ENABLE, 
	"EXCEPTION" CLOB NOT NULL ENABLE, 
	"FAILED_AT" TIMESTAMP (6) NOT NULL ENABLE, 
	 CONSTRAINT "FAILED_JOBS_ID_PK" PRIMARY KEY ("ID")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS NOCOMPRESS LOGGING
  TABLESPACE "USERS"  ENABLE, 
	 CONSTRAINT "FAILED_JOBS_UUID_UK" UNIQUE ("UUID")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS NOCOMPRESS LOGGING
  TABLESPACE "USERS"  ENABLE
   ) SEGMENT CREATION DEFERRED 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  TABLESPACE "USERS" 
 LOB ("CONNECTION") STORE AS BASICFILE (
  TABLESPACE "USERS" ENABLE STORAGE IN ROW CHUNK 8192 RETENTION 
  NOCACHE LOGGING ) 
 LOB ("QUEUE") STORE AS BASICFILE (
  TABLESPACE "USERS" ENABLE STORAGE IN ROW CHUNK 8192 RETENTION 
  NOCACHE LOGGING ) 
 LOB ("PAYLOAD") STORE AS BASICFILE (
  TABLESPACE "USERS" ENABLE STORAGE IN ROW CHUNK 8192 RETENTION 
  NOCACHE LOGGING ) 
 LOB ("EXCEPTION") STORE AS BASICFILE (
  TABLESPACE "USERS" ENABLE STORAGE IN ROW CHUNK 8192 RETENTION 
  NOCACHE LOGGING )
--------------------------------------------------------
--  DDL for Table CLUBSLEAGUES
--------------------------------------------------------

  CREATE TABLE "CLUBSLEAGUES" 
   (	"CLUB_ID_LEAGUE" NUMBER, 
	"CLUB_ID" NUMBER NOT NULL ENABLE, 
	"LEAGUE_ID" NUMBER NOT NULL ENABLE, 
	"NUMBER_OF_PLAYED_MATCHES" NUMBER, 
	"NUMBER_OF_WON_MATCHES" NUMBER, 
	"NUMBER_OF_DRAWN_MATCHES" NUMBER, 
	"NUMBER_OF_LOSTS" NUMBER, 
	"NUMBER_OF_POINTS" NUMBER, 
	 PRIMARY KEY ("CLUB_ID_LEAGUE")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"  ENABLE, 
	 FOREIGN KEY ("CLUB_ID")
	  REFERENCES "CLUBS" ("CLUB_ID") ENABLE, 
	 FOREIGN KEY ("LEAGUE_ID")
	  REFERENCES "LEAGUES" ("LEAGUE_ID") ENABLE
   ) SEGMENT CREATION IMMEDIATE 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"
--------------------------------------------------------
--  DDL for Table CLUBS
--------------------------------------------------------

  CREATE TABLE "CLUBS" 
   (	"CLUB_ID" NUMBER, 
	"NAME" VARCHAR2(150) NOT NULL ENABLE, 
	"CREST" BLOB, 
	"HOME_STADIUM" VARCHAR2(150), 
	"IS_NATIONAL" CHAR(1) NOT NULL ENABLE, 
	 CHECK (is_national IN ('Y', 'N')) ENABLE, 
	 PRIMARY KEY ("CLUB_ID")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"  ENABLE
   ) SEGMENT CREATION IMMEDIATE 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS" 
 LOB ("CREST") STORE AS BASICFILE (
  TABLESPACE "USERS" ENABLE STORAGE IN ROW CHUNK 8192 RETENTION 
  NOCACHE LOGGING 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT))
--------------------------------------------------------
--  DDL for Table CHANGES
--------------------------------------------------------

  CREATE TABLE "CHANGES" 
   (	"CHANGE_ID" NUMBER, 
	"MATCH_ID" NUMBER NOT NULL ENABLE, 
	"PLAYER_IN_ID" NUMBER NOT NULL ENABLE, 
	"PLAYER_OUT_ID" NUMBER NOT NULL ENABLE, 
	"MINUTE" NUMBER NOT NULL ENABLE, 
	 PRIMARY KEY ("CHANGE_ID")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"  ENABLE, 
	 FOREIGN KEY ("MATCH_ID")
	  REFERENCES "MATCHES" ("MATCH_ID") ENABLE, 
	 FOREIGN KEY ("PLAYER_IN_ID")
	  REFERENCES "PLAYERS" ("PLAYER_ID") ENABLE, 
	 FOREIGN KEY ("PLAYER_OUT_ID")
	  REFERENCES "PLAYERS" ("PLAYER_ID") ENABLE
   ) SEGMENT CREATION IMMEDIATE 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"
--------------------------------------------------------
--  DDL for Table CARDS
--------------------------------------------------------

  CREATE TABLE "CARDS" 
   (	"CARD_ID" NUMBER, 
	"MATCH_ID" NUMBER NOT NULL ENABLE, 
	"CLUB_ID" NUMBER NOT NULL ENABLE, 
	"PLAYER_ID" NUMBER NOT NULL ENABLE, 
	"MINUTE" NUMBER NOT NULL ENABLE, 
	"TYPE" VARCHAR2(10) NOT NULL ENABLE, 
	 CHECK (type IN ('yellow', 'red')) ENABLE, 
	 PRIMARY KEY ("CARD_ID")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"  ENABLE, 
	 FOREIGN KEY ("MATCH_ID")
	  REFERENCES "MATCHES" ("MATCH_ID") ENABLE, 
	 FOREIGN KEY ("CLUB_ID")
	  REFERENCES "CLUBS" ("CLUB_ID") ENABLE, 
	 FOREIGN KEY ("PLAYER_ID")
	  REFERENCES "PLAYERS" ("PLAYER_ID") ENABLE
   ) SEGMENT CREATION IMMEDIATE 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"
--------------------------------------------------------
--  DDL for Table CACHE_LOCKS
--------------------------------------------------------

  CREATE TABLE "CACHE_LOCKS" 
   (	"KEY" VARCHAR2(255) NOT NULL ENABLE, 
	"OWNER" VARCHAR2(255) NOT NULL ENABLE, 
	"EXPIRATION" NUMBER(10,0) NOT NULL ENABLE, 
	 CONSTRAINT "CACHE_LOCKS_KEY_PK" PRIMARY KEY ("KEY")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS NOCOMPRESS LOGGING
  TABLESPACE "USERS"  ENABLE
   ) SEGMENT CREATION DEFERRED 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  TABLESPACE "USERS"
--------------------------------------------------------
--  DDL for Table CACHE
--------------------------------------------------------

  CREATE TABLE "CACHE" 
   (	"KEY" VARCHAR2(255) NOT NULL ENABLE, 
	"VALUE" CLOB NOT NULL ENABLE, 
	"EXPIRATION" NUMBER(10,0) NOT NULL ENABLE, 
	 CONSTRAINT "CACHE_KEY_PK" PRIMARY KEY ("KEY")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"  ENABLE
   ) SEGMENT CREATION IMMEDIATE 
  PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS" 
 LOB ("VALUE") STORE AS BASICFILE (
  TABLESPACE "USERS" ENABLE STORAGE IN ROW CHUNK 8192 RETENTION 
  NOCACHE LOGGING 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT))

--------------------------------------------------------
--  Constraints for Table USERS
--------------------------------------------------------

  ALTER TABLE "USERS" MODIFY ("ID" NOT NULL ENABLE)
 
  ALTER TABLE "USERS" MODIFY ("NAME" NOT NULL ENABLE)
 
  ALTER TABLE "USERS" MODIFY ("EMAIL" NOT NULL ENABLE)
 
  ALTER TABLE "USERS" MODIFY ("PASSWORD" NOT NULL ENABLE)
 
  ALTER TABLE "USERS" ADD CONSTRAINT "USERS_EMAIL_UK" UNIQUE ("EMAIL")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"  ENABLE
 
  ALTER TABLE "USERS" ADD CONSTRAINT "USERS_ID_PK" PRIMARY KEY ("ID")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"  ENABLE
--------------------------------------------------------
--  Constraints for Table SESSIONS
--------------------------------------------------------

  ALTER TABLE "SESSIONS" ADD CONSTRAINT "SESSIONS_ID_PK" PRIMARY KEY ("ID")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"  ENABLE
 
  ALTER TABLE "SESSIONS" MODIFY ("ID" NOT NULL ENABLE)
 
  ALTER TABLE "SESSIONS" MODIFY ("PAYLOAD" NOT NULL ENABLE)
 
  ALTER TABLE "SESSIONS" MODIFY ("LAST_ACTIVITY" NOT NULL ENABLE)
--------------------------------------------------------
--  Constraints for Table PRESSARTICLES
--------------------------------------------------------

  ALTER TABLE "PRESSARTICLES" MODIFY ("TITLE" NOT NULL ENABLE)
 
  ALTER TABLE "PRESSARTICLES" MODIFY ("CATEGORY" NOT NULL ENABLE)
 
  ALTER TABLE "PRESSARTICLES" MODIFY ("CONTENT" NOT NULL ENABLE)
 
  ALTER TABLE "PRESSARTICLES" MODIFY ("PUBLICATION_DATE" NOT NULL ENABLE)
 
  ALTER TABLE "PRESSARTICLES" MODIFY ("USER_ID" NOT NULL ENABLE)
 
  ALTER TABLE "PRESSARTICLES" ADD PRIMARY KEY ("ID_ARTICLE")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"  ENABLE
--------------------------------------------------------
--  Constraints for Table PLAYERSCLUBS
--------------------------------------------------------

  ALTER TABLE "PLAYERSCLUBS" MODIFY ("PLAYER_ID" NOT NULL ENABLE)
 
  ALTER TABLE "PLAYERSCLUBS" MODIFY ("CLUB_ID_LEAGUE" NOT NULL ENABLE)
 
  ALTER TABLE "PLAYERSCLUBS" ADD PRIMARY KEY ("PLAYER_CLUB_ID")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"  ENABLE
--------------------------------------------------------
--  Constraints for Table PLAYERS
--------------------------------------------------------

  ALTER TABLE "PLAYERS" MODIFY ("NAME" NOT NULL ENABLE)
 
  ALTER TABLE "PLAYERS" MODIFY ("SURNAME" NOT NULL ENABLE)
 
  ALTER TABLE "PLAYERS" MODIFY ("YEAR_OF_PLAY" NOT NULL ENABLE)
 
  ALTER TABLE "PLAYERS" ADD PRIMARY KEY ("PLAYER_ID")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"  ENABLE
--------------------------------------------------------
--  Constraints for Table PASSWORD_RESET_TOKENS
--------------------------------------------------------

  ALTER TABLE "PASSWORD_RESET_TOKENS" ADD CONSTRAINT "PASSWORD_RESET_TOKENS_EMAIL_PK" PRIMARY KEY ("EMAIL")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS NOCOMPRESS LOGGING
  TABLESPACE "USERS"  ENABLE
 
  ALTER TABLE "PASSWORD_RESET_TOKENS" MODIFY ("EMAIL" NOT NULL ENABLE)
 
  ALTER TABLE "PASSWORD_RESET_TOKENS" MODIFY ("TOKEN" NOT NULL ENABLE)
--------------------------------------------------------
--  Constraints for Table MIGRATIONS
--------------------------------------------------------

  ALTER TABLE "MIGRATIONS" ADD CONSTRAINT "MIGRATIONS_ID_PK" PRIMARY KEY ("ID")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"  ENABLE
 
  ALTER TABLE "MIGRATIONS" MODIFY ("ID" NOT NULL ENABLE)
 
  ALTER TABLE "MIGRATIONS" MODIFY ("MIGRATION" NOT NULL ENABLE)
 
  ALTER TABLE "MIGRATIONS" MODIFY ("BATCH" NOT NULL ENABLE)
--------------------------------------------------------
--  Constraints for Table MATCHES
--------------------------------------------------------

  ALTER TABLE "MATCHES" MODIFY ("LEAGUE_ID" NOT NULL ENABLE)
 
  ALTER TABLE "MATCHES" MODIFY ("CLUB_1_ID" NOT NULL ENABLE)
 
  ALTER TABLE "MATCHES" MODIFY ("CLUB_2_ID" NOT NULL ENABLE)
 
  ALTER TABLE "MATCHES" MODIFY ("LEVEL_OF_PLAY" NOT NULL ENABLE)
 
  ALTER TABLE "MATCHES" ADD CHECK (level_of_play IN ('Group', '1/128', '1/64', '1/32', '1/16', '1/8', '1/4', '1/2', 'Final')) ENABLE
 
  ALTER TABLE "MATCHES" ADD PRIMARY KEY ("MATCH_ID")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"  ENABLE
 
  ALTER TABLE "MATCHES" MODIFY ("MATCH_DATE" NOT NULL ENABLE)
--------------------------------------------------------
--  Constraints for Table LEAGUES
--------------------------------------------------------

  ALTER TABLE "LEAGUES" MODIFY ("NAME" NOT NULL ENABLE)
 
  ALTER TABLE "LEAGUES" MODIFY ("YEAR_OF_PLAY" NOT NULL ENABLE)
 
  ALTER TABLE "LEAGUES" ADD PRIMARY KEY ("LEAGUE_ID")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"  ENABLE
--------------------------------------------------------
--  Constraints for Table JOBS
--------------------------------------------------------

  ALTER TABLE "JOBS" ADD CONSTRAINT "JOBS_ID_PK" PRIMARY KEY ("ID")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS NOCOMPRESS LOGGING
  TABLESPACE "USERS"  ENABLE
 
  ALTER TABLE "JOBS" MODIFY ("ID" NOT NULL ENABLE)
 
  ALTER TABLE "JOBS" MODIFY ("QUEUE" NOT NULL ENABLE)
 
  ALTER TABLE "JOBS" MODIFY ("PAYLOAD" NOT NULL ENABLE)
 
  ALTER TABLE "JOBS" MODIFY ("ATTEMPTS" NOT NULL ENABLE)
 
  ALTER TABLE "JOBS" MODIFY ("AVAILABLE_AT" NOT NULL ENABLE)
 
  ALTER TABLE "JOBS" MODIFY ("CREATED_AT" NOT NULL ENABLE)
--------------------------------------------------------
--  Constraints for Table JOB_BATCHES
--------------------------------------------------------

  ALTER TABLE "JOB_BATCHES" ADD CONSTRAINT "JOB_BATCHES_ID_PK" PRIMARY KEY ("ID")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS NOCOMPRESS LOGGING
  TABLESPACE "USERS"  ENABLE
 
  ALTER TABLE "JOB_BATCHES" MODIFY ("ID" NOT NULL ENABLE)
 
  ALTER TABLE "JOB_BATCHES" MODIFY ("NAME" NOT NULL ENABLE)
 
  ALTER TABLE "JOB_BATCHES" MODIFY ("TOTAL_JOBS" NOT NULL ENABLE)
 
  ALTER TABLE "JOB_BATCHES" MODIFY ("PENDING_JOBS" NOT NULL ENABLE)
 
  ALTER TABLE "JOB_BATCHES" MODIFY ("FAILED_JOBS" NOT NULL ENABLE)
 
  ALTER TABLE "JOB_BATCHES" MODIFY ("FAILED_JOB_IDS" NOT NULL ENABLE)
 
  ALTER TABLE "JOB_BATCHES" MODIFY ("CREATED_AT" NOT NULL ENABLE)
--------------------------------------------------------
--  Constraints for Table GOALS
--------------------------------------------------------

  ALTER TABLE "GOALS" MODIFY ("MATCH_ID" NOT NULL ENABLE)
 
  ALTER TABLE "GOALS" MODIFY ("CLUB_ID" NOT NULL ENABLE)
 
  ALTER TABLE "GOALS" MODIFY ("PLAYER_ID" NOT NULL ENABLE)
 
  ALTER TABLE "GOALS" MODIFY ("MINUTE" NOT NULL ENABLE)
 
  ALTER TABLE "GOALS" MODIFY ("TYPE" NOT NULL ENABLE)
 
  ALTER TABLE "GOALS" ADD CHECK (type IN ('normal', 'own_goal', 'penalty', 'free_kick')) ENABLE
 
  ALTER TABLE "GOALS" ADD PRIMARY KEY ("GOAL_ID")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"  ENABLE
--------------------------------------------------------
--  Constraints for Table FAVOURITESCLUBS
--------------------------------------------------------

  ALTER TABLE "FAVOURITESCLUBS" MODIFY ("USER_ID" NOT NULL ENABLE)
 
  ALTER TABLE "FAVOURITESCLUBS" MODIFY ("CLUB_ID" NOT NULL ENABLE)
 
  ALTER TABLE "FAVOURITESCLUBS" ADD PRIMARY KEY ("FAVORITE_ID")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"  ENABLE
--------------------------------------------------------
--  Constraints for Table FAILED_JOBS
--------------------------------------------------------

  ALTER TABLE "FAILED_JOBS" ADD CONSTRAINT "FAILED_JOBS_ID_PK" PRIMARY KEY ("ID")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS NOCOMPRESS LOGGING
  TABLESPACE "USERS"  ENABLE
 
  ALTER TABLE "FAILED_JOBS" ADD CONSTRAINT "FAILED_JOBS_UUID_UK" UNIQUE ("UUID")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS NOCOMPRESS LOGGING
  TABLESPACE "USERS"  ENABLE
 
  ALTER TABLE "FAILED_JOBS" MODIFY ("ID" NOT NULL ENABLE)
 
  ALTER TABLE "FAILED_JOBS" MODIFY ("UUID" NOT NULL ENABLE)
 
  ALTER TABLE "FAILED_JOBS" MODIFY ("CONNECTION" NOT NULL ENABLE)
 
  ALTER TABLE "FAILED_JOBS" MODIFY ("QUEUE" NOT NULL ENABLE)
 
  ALTER TABLE "FAILED_JOBS" MODIFY ("PAYLOAD" NOT NULL ENABLE)
 
  ALTER TABLE "FAILED_JOBS" MODIFY ("EXCEPTION" NOT NULL ENABLE)
 
  ALTER TABLE "FAILED_JOBS" MODIFY ("FAILED_AT" NOT NULL ENABLE)
--------------------------------------------------------
--  Constraints for Table CLUBSLEAGUES
--------------------------------------------------------

  ALTER TABLE "CLUBSLEAGUES" MODIFY ("CLUB_ID" NOT NULL ENABLE)
 
  ALTER TABLE "CLUBSLEAGUES" MODIFY ("LEAGUE_ID" NOT NULL ENABLE)
 
  ALTER TABLE "CLUBSLEAGUES" ADD PRIMARY KEY ("CLUB_ID_LEAGUE")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"  ENABLE
--------------------------------------------------------
--  Constraints for Table CLUBS
--------------------------------------------------------

  ALTER TABLE "CLUBS" MODIFY ("NAME" NOT NULL ENABLE)
 
  ALTER TABLE "CLUBS" MODIFY ("IS_NATIONAL" NOT NULL ENABLE)
 
  ALTER TABLE "CLUBS" ADD CHECK (is_national IN ('Y', 'N')) ENABLE
 
  ALTER TABLE "CLUBS" ADD PRIMARY KEY ("CLUB_ID")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"  ENABLE
--------------------------------------------------------
--  Constraints for Table CHANGES
--------------------------------------------------------

  ALTER TABLE "CHANGES" MODIFY ("MATCH_ID" NOT NULL ENABLE)
 
  ALTER TABLE "CHANGES" MODIFY ("PLAYER_IN_ID" NOT NULL ENABLE)
 
  ALTER TABLE "CHANGES" MODIFY ("PLAYER_OUT_ID" NOT NULL ENABLE)
 
  ALTER TABLE "CHANGES" MODIFY ("MINUTE" NOT NULL ENABLE)
 
  ALTER TABLE "CHANGES" ADD PRIMARY KEY ("CHANGE_ID")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"  ENABLE
--------------------------------------------------------
--  Constraints for Table CARDS
--------------------------------------------------------

  ALTER TABLE "CARDS" MODIFY ("MATCH_ID" NOT NULL ENABLE)
 
  ALTER TABLE "CARDS" MODIFY ("CLUB_ID" NOT NULL ENABLE)
 
  ALTER TABLE "CARDS" MODIFY ("PLAYER_ID" NOT NULL ENABLE)
 
  ALTER TABLE "CARDS" MODIFY ("MINUTE" NOT NULL ENABLE)
 
  ALTER TABLE "CARDS" MODIFY ("TYPE" NOT NULL ENABLE)
 
  ALTER TABLE "CARDS" ADD CHECK (type IN ('yellow', 'red')) ENABLE
 
  ALTER TABLE "CARDS" ADD PRIMARY KEY ("CARD_ID")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"  ENABLE
--------------------------------------------------------
--  Constraints for Table CACHE_LOCKS
--------------------------------------------------------

  ALTER TABLE "CACHE_LOCKS" ADD CONSTRAINT "CACHE_LOCKS_KEY_PK" PRIMARY KEY ("KEY")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS NOCOMPRESS LOGGING
  TABLESPACE "USERS"  ENABLE
 
  ALTER TABLE "CACHE_LOCKS" MODIFY ("KEY" NOT NULL ENABLE)
 
  ALTER TABLE "CACHE_LOCKS" MODIFY ("OWNER" NOT NULL ENABLE)
 
  ALTER TABLE "CACHE_LOCKS" MODIFY ("EXPIRATION" NOT NULL ENABLE)
--------------------------------------------------------
--  Constraints for Table CACHE
--------------------------------------------------------

  ALTER TABLE "CACHE" ADD CONSTRAINT "CACHE_KEY_PK" PRIMARY KEY ("KEY")
  USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS 
  STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
  PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT)
  TABLESPACE "USERS"  ENABLE
 
  ALTER TABLE "CACHE" MODIFY ("KEY" NOT NULL ENABLE)
 
  ALTER TABLE "CACHE" MODIFY ("VALUE" NOT NULL ENABLE)
 
  ALTER TABLE "CACHE" MODIFY ("EXPIRATION" NOT NULL ENABLE)
--------------------------------------------------------
--  Ref Constraints for Table PLAYERSCLUBS
--------------------------------------------------------

  ALTER TABLE "PLAYERSCLUBS" ADD FOREIGN KEY ("PLAYER_ID")
	  REFERENCES "PLAYERS" ("PLAYER_ID") ENABLE
 
  ALTER TABLE "PLAYERSCLUBS" ADD FOREIGN KEY ("CLUB_ID_LEAGUE")
	  REFERENCES "CLUBSLEAGUES" ("CLUB_ID_LEAGUE") ENABLE
--------------------------------------------------------
--  Ref Constraints for Table MATCHES
--------------------------------------------------------

  ALTER TABLE "MATCHES" ADD FOREIGN KEY ("LEAGUE_ID")
	  REFERENCES "LEAGUES" ("LEAGUE_ID") ENABLE
 
  ALTER TABLE "MATCHES" ADD FOREIGN KEY ("CLUB_1_ID")
	  REFERENCES "CLUBS" ("CLUB_ID") ENABLE
 
  ALTER TABLE "MATCHES" ADD FOREIGN KEY ("CLUB_2_ID")
	  REFERENCES "CLUBS" ("CLUB_ID") ENABLE
--------------------------------------------------------
--  Ref Constraints for Table GOALS
--------------------------------------------------------

  ALTER TABLE "GOALS" ADD FOREIGN KEY ("MATCH_ID")
	  REFERENCES "MATCHES" ("MATCH_ID") ENABLE
 
  ALTER TABLE "GOALS" ADD FOREIGN KEY ("CLUB_ID")
	  REFERENCES "CLUBS" ("CLUB_ID") ENABLE
 
  ALTER TABLE "GOALS" ADD FOREIGN KEY ("PLAYER_ID")
	  REFERENCES "PLAYERS" ("PLAYER_ID") ENABLE
--------------------------------------------------------
--  Ref Constraints for Table FAVOURITESCLUBS
--------------------------------------------------------

  ALTER TABLE "FAVOURITESCLUBS" ADD FOREIGN KEY ("USER_ID")
	  REFERENCES "USERS" ("ID") ENABLE
 
  ALTER TABLE "FAVOURITESCLUBS" ADD FOREIGN KEY ("CLUB_ID")
	  REFERENCES "CLUBS" ("CLUB_ID") ENABLE
--------------------------------------------------------
--  Ref Constraints for Table CLUBSLEAGUES
--------------------------------------------------------

  ALTER TABLE "CLUBSLEAGUES" ADD FOREIGN KEY ("CLUB_ID")
	  REFERENCES "CLUBS" ("CLUB_ID") ENABLE
 
  ALTER TABLE "CLUBSLEAGUES" ADD FOREIGN KEY ("LEAGUE_ID")
	  REFERENCES "LEAGUES" ("LEAGUE_ID") ENABLE
--------------------------------------------------------
--  Ref Constraints for Table CHANGES
--------------------------------------------------------

  ALTER TABLE "CHANGES" ADD FOREIGN KEY ("MATCH_ID")
	  REFERENCES "MATCHES" ("MATCH_ID") ENABLE
 
  ALTER TABLE "CHANGES" ADD FOREIGN KEY ("PLAYER_IN_ID")
	  REFERENCES "PLAYERS" ("PLAYER_ID") ENABLE
 
  ALTER TABLE "CHANGES" ADD FOREIGN KEY ("PLAYER_OUT_ID")
	  REFERENCES "PLAYERS" ("PLAYER_ID") ENABLE
--------------------------------------------------------
--  Ref Constraints for Table CARDS
--------------------------------------------------------

  ALTER TABLE "CARDS" ADD FOREIGN KEY ("MATCH_ID")
	  REFERENCES "MATCHES" ("MATCH_ID") ENABLE
 
  ALTER TABLE "CARDS" ADD FOREIGN KEY ("CLUB_ID")
	  REFERENCES "CLUBS" ("CLUB_ID") ENABLE
 
  ALTER TABLE "CARDS" ADD FOREIGN KEY ("PLAYER_ID")
	  REFERENCES "PLAYERS" ("PLAYER_ID") ENABLE

```

</details>

# Zastosowane rozwiązania zwiększające dostępność (Deklaracja zgodności z WCAG)

Aplikacja została zaprojektowana z uwzględnieniem wytycznych WCAG 2.1 na poziomie AA. Poniżej przedstawiono konkretne rozwiązania wdrożone w projekcie, które wspierają osoby z różnymi dysfunkcjami (wzrok, słuch, koordynacja ruchowa):

## 1. Responsywność interfejsu
Strona automatycznie dostosowuje się do szerokości ekranu urządzenia, zapewniając czytelność i dostępność informacji zarówno na komputerach, jak i urządzeniach mobilnych.

## 2. Logiczna struktura treści
Do budowy interfejsu używane są semantyczne znaczniki HTML, takie jak nagłówki (`<h1>`, `<h2>`, itd.), listy i sekcje, co ułatwia nawigację oraz zrozumienie struktury strony przez technologie asystujące.

## 3. Kontrast kolorystyczny
Kolory tekstu i tła zostały dobrane w taki sposób, aby zapewnić odpowiedni kontrast, zgodnie z wymaganiami WCAG, co ułatwia czytanie osobom słabowidzącym.

## 4. Czytelność przy powiększeniu
Interfejs zachowuje pełną funkcjonalność i czytelność przy powiększeniu tekstu do minimum 200%, co wspiera osoby z ograniczonym wzrokiem.

## 5. Brak ograniczeń czasowych
Użytkownicy nie są ograniczani czasowo podczas wykonywania czynności, takich jak wypełnianie formularzy.

## 6. Unikanie migających treści
W aplikacji nie stosuje się migających elementów, co zapobiega wywoływaniu ataków epilepsji.

## 7. Opisowe nagłówki i uporządkowanie treści
Wszystkie sekcje i podstrony posiadają opisowe, łatwe do zidentyfikowania nagłówki, co ułatwia orientację w treści.

## 8. Przewidywalna nawigacja i spójność interfejsu
Nawigacja oraz układ elementów są spójne na wszystkich podstronach, dzięki czemu użytkownik zawsze wie, czego się spodziewać.

## 9. Prosty i zrozumiały język
W treściach aplikacji unika się żargonu, skrótów i idiomów, stosując prosty, zrozumiały język.

## 10. Deklaracja języka strony
W kodzie strony określono język główny (`<html lang="pl">`), co umożliwia poprawne działanie czytników ekranu i innych technologii wspomagających.