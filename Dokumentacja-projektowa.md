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

| Nazwa przypadku użycia      | Przeglądanie artykułów prasowych                                        |
|------------------------------|-------------------------------------------------------------------------|
| Cel                         | Wyświetlenie artykułu prasowego napisanego przez dziennikarza sportowego. |
| Warunki wstępne             | Użytkownik musi być zalogowany.                                         |
| Warunek zakończenia sukcesem| Artykuł został wyświetlony.                                             |
| Stan końcowy - niepowodzenie| Artykuł nie został znaleziony.                                          |
| Główni aktorzy              | Kibic, dziennikarz sportowy.                                            |
| Aktorzy współuczestniczący  | -                                                                       |
| Wywołanie                   | Użytkownik wybiera z zakładki *Wiadomości* artykuł.                       |
| Include                     | -                                                                       |
| Extend                      | -                                                                       |
| Główny przepływ             | 1. Wybranie odpowiedniej kategorii artykułów.  <br> 2. Wybranie konkretnego artykułu.  <br> 3. Wyświetlenie artykułu. |
| Rozszerzenia                | 3.1 Niepoprawne wyświetlenie artykułu.                                  |

## Przeglądanie ulubionych klubów

| Nazwa przypadku użycia      | Przeglądanie ulubionych klubów                                           |
|------------------------------|---------------------------------------------------------------------------|
| Cel                         | Wyświetlenie klubów i lig ustawionych jako ulubione.                      |
| Warunki wstępne             | Użytkownik musi być zalogowany.                                          |
| Warunek zakończenia sukcesem| Lista ulubionych została wyświetlona.                                   |
| Stan końcowy - niepowodzenie| Lista ulubionych nie została wyświetlona.                               |
| Główni aktorzy              | Kibic, dziennikarz sportowy.                                             |
| Aktorzy współuczestniczący  | -                                                                         |
| Wywołanie                   | Użytkownik wybiera zakładkę Ulubione.                                    |
| Include                     | -                                                                         |
| Extend                      | Przeglądanie informacji o klubie                                        |
| Główny przepływ             | 1. System wczytuje listę ulubionych klubów użytkownika. <br> 2. System wyświetla listę ulubionych klubów. |
| Rozszerzenia                | 2.1 System wyświetla komunikat o błędzie, jeśli wystąpił problem z wczytaniem ulubionych klubów. |

## Przeglądanie informacji o klubie

| Nazwa przypadku użycia      | Przeglądanie informacji o klubie                                        |
|------------------------------|--------------------------------------------------------------------------|
| Cel                         | Wyświetlenie informacji o klubie.                                        |
| Warunki wstępne             | Użytkownik musi być zalogowany.                                          |
| Warunek zakończenia sukcesem| Informacje o klubie zostały wyświetlone.                                 |
| Stan końcowy - niepowodzenie| Informacje o klubie nie zostały wyświetlone.                             |
| Główni aktorzy              | Kibic, dziennikarz sportowy.                                             |
| Aktorzy współuczestniczący  | -                                                                        |
| Wywołanie                   | Użytkownik wybiera klub.                                                 |
| Include                     | -                                                                        |
| Extend                      | Przeglądanie najważniejszych informacji o meczu.<br> Przeglądanie danych piłkarza. |
| Główny przepływ             | 1. System pobiera dane dotyczące wybranego klubu z bazy danych. <br> 2. Wyświetlenie podstawowych informacji: nazwa, logo, rok założenia, stadion, trener. <br> 3. Wyświetlenie statystyk klubu: mecze, zwycięstwa, remisy, porażki, bilans bramek. <br> 4. Lista nadchodzących meczów <br> 5. Lista zawodników z imieniem, nazwiskiem, zdjęciem. |
| Rozszerzenia                | 1.1 Komunikat o błędzie, jeśli dane nie mogą zostać pobrane.             |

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

| Nazwa przypadku użycia      | Zarejestruj się                                                           |
|-----------------------------|----------------------------------------------------------------------------|
| Cel                         | Stworzenie nowego użytkownika Kibic                                       |
| Warunki wstępne             | Konto o podanym e-mailu nie istnieje                                      |
| Warunek zakończenia sukcesem| Konto zostało utworzone                                                   |
| Stan końcowy - niepowodzenie| Konto nie zostało utworzone                                               |
| Główni aktorzy              | Kibic                                                                      |
| Aktorzy współuczestniczący  | -                                                                          |
| Wywołanie                   | Wybranie opcji Zarejestruj się                                             |
| Include                     | -                                                                          |
| Extend                      | -                                                                          |
| Główny przepływ             | 1. Wyświetlenie formularza rejestracyjnego <br> 2. Wprowadzenie e-maila <br> 3. Wprowadzenie hasła <br> 4. Wprowadzenie ponownie hasła <br> 5. Zatwierdzenie danych <br> 6. Utworzenie konta |
| Rozszerzenia                | 6.1 Utworzenie nowego użytkownika nie powiodło się                         |

## Zarządzanie profilem

| Nazwa przypadku użycia      | Zarządzanie profilem                                                       |
|-----------------------------|----------------------------------------------------------------------------|
| Cel                         | Skonfigurowanie konta użytkownika                                         |
| Warunki wstępne             | Użytkownik musi być zalogowany                                            |
| Warunek zakończenia sukcesem| Użytkownikowi udało się poprawnie skonfigurować profil                    |
| Stan końcowy - niepowodzenie| Użytkownikowi nie udało się poprawnie skonfigurować profilu              |
| Główni aktorzy              | Kibic, dziennikarz sportowy, administrator                                 |
| Aktorzy współuczestniczący  | -                                                                          |
| Wywołanie                   | Użytkownik wybiera opcję Ustawienia konta                                  |
| Include                     | -                                                                          |
| Extend                      | -                                                                          |
| Główny przepływ             | 1. Wybór trybu jasnego lub ciemnego <br> 2. Ustawienie formatu waluty <br> 3. Włączenie/wyłączenie kursów <br> 4. Konfiguracja powiadomień <br> 5. Zatwierdzenie zmian |
| Rozszerzenia                | 1.1 Błąd ustawienia kolorystyki <br> 2.1 Błąd ustawienia formatu waluty <br> 3.1 Błąd zmiany ustawień kursów <br> 4.1 Błąd konfiguracji powiadomień |

## Tworzenie kont dziennikarzy

| Nazwa przypadku użycia      | Tworzenie kont dziennikarzy                                                |
|-----------------------------|----------------------------------------------------------------------------|
| Cel                         | Utworzenie nowego konta dziennikarza sportowego                           |
| Warunki wstępne             | -                                                                          |
| Warunek zakończenia sukcesem| Konto zostało utworzone                                                   |
| Stan końcowy - niepowodzenie| Konto nie zostało utworzone                                               |
| Główni aktorzy              | Administrator                                                              |
| Aktorzy współuczestniczący  | -                                                                          |
| Wywołanie                   | Administrator wybiera opcję stworzenia konta dziennikarza                  |
| Include                     | -                                                                          |
| Extend                      | -                                                                          |
| Główny przepływ             | 1. Wyświetlenie formularza <br> 2. Wprowadzenie danych <br> 3. Zatwierdzenie <br> 4. Walidacja <br> 5. Utworzenie konta z rolą <br> 6. Wyświetlenie komunikatu |
| Rozszerzenia                | 5.1 Nie udało się utworzyć nowego użytkownika                              |
