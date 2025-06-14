# GolInfo

Skrót: GI

Autorzy: Paweł Krzyżaniak, Dawid Sokół

Adres strony: https://projekt-systemu-1.onrender.com/

# Cel projektu

Celem projektu jest stworzenie aplikacji sieciowej, która umożliwi użytkownikom łatwy dostęp do
informacji o meczach piłkarskich, drużynach oraz zawodnikach w jednym miejscu. Użytkownicy
będą mieli również możliwość czytania aktualnych artykułów prasowych związanych ze światem
piłki nożnej.

Serwis będzie intuicyjny i dostępny zarówno na komputerach, jak i urządzeniach mobilnych.

Docelowym odbiorcą są kibice piłki nożnej – zarówno ci śledzący rozgrywki okazjonalnie, jak i bardziej zaangażowani fani, którzy chcą mieć szybki dostęp do wyników.

Dochody z projektu będą generowane dzięki reklamom Google Ads oraz współpracy z
zaprzyjaźnionym bukmacherem, co pozwoli na dalszy rozwój serwisu i jego bieżące utrzymanie.

# Zakres projektu

System „GolInfo” umożliwia użytkownikom przeglądanie informacji o ligach, klubach, piłkarzach oraz meczach piłkarskich, a także zarządzanie listą ulubionych klubów po zalogowaniu. Oferuje funkcje rejestracji i logowania, prezentuje szczegółowe dane oraz statystyki dotyczące rozgrywek, drużyn i zawodników. System został zaprojektowany z myślą o przejrzystości interfejsu oraz intuicyjnej obsłudze przez użytkownika.

# Architektura

Aplikacja została zaprojektowana w oparciu o wzorzec Widok-Kontroler, który jest domyślnie wspierany przez framework Laravel. Logika aplikacji została podzielona na dwie główne warstwy:

- Kontroler – warstwa pośrednicząca pomiędzy widokami a modelami. Odpowiada za przetwarzanie żądań użytkownika, pobieranie danych z modelu i przekazywanie ich do widoku.

- Widok – odpowiada za prezentację danych użytkownikowi. Wykorzystano blade templates w Laravelu do tworzenia szablonów HTML.

# Wymagania funkcjonalne

## 1. Przeglądanie lig
Lista lig:
- Aplikacja umożliwia przeglądanie dostępnych lig, takich jak Premier League, La Liga, Serie A itp.
- Lista jest filtrowana i sortowana według kraju lub popularności.
- Szczegóły ligi: Wybór ligi otwiera szczegóły, w tym aktualną tabelę, terminarz, statystyki drużyn oraz informacje o nadchodzących meczach.

Przeglądanie meczów w lidze:
- Terminarz meczów:
  - Aplikacja prezentuje użytkownikom kalendarz z nadchodzącymi i minionymi meczami
w wybranej lidze, z możliwością filtrowania według daty oraz drużyny.
- Szczegóły meczu:
  - Kliknięcie meczu prowadzi do szczegółowych informacji o składach, wynikach oraz kluczowych momentach meczu.

Tabela ligowa:
- Wyświetla aktualny ranking drużyn w danej lidze, na podstawie rozegranych meczów i zdobytych punktów.
- Punkty i statystyki drużynowe:
  - Liczba punktów: Sumaryczna liczba punktów zdobytych przez drużynę w sezonie.
  - Ilość wygranych, przegranych i remisów: Wskaźniki pokazujące formę drużyny.
  - Bilans bramkowy: Różnica pomiędzy strzelonymi a straconymi bramkami.
Archiwum:
- Lista poprzednich sezonów: Umożliwia przeglądanie wyników z poprzednich sezonów dla
każdej ligi, np. Ekstraklasa 2023/2024, Serie A 2022/2023.
- Dostęp do szczegółów: Każdy poprzedni sezon zawiera tabelę ligową, terminarz, statystyki
drużynowe i szczegóły wybranych meczów.

## 2. Przeglądanie przebiegu meczu
Minuta zdarzenia i typ zdarzenia:
- Aplikacja pokazuje najważniejsze wydarzenia meczu, wyświetlając czas (minuta) i typ
zdarzenia, takie jak kartki, bramki, zmiany zawodników, które wydarzyły się w meczu.
- Szczegóły składu obu drużyn z informacjami o zawodnikach, w tym kapitanie, trenerze oraz
strategii gry.

Statystyki meczu:
- Posiadanie piłki: Procentowy udział posiadania piłki przez każdą drużynę.
- Sytuacje bramkowe: Liczba sytuacji bramkowych obu drużyn.
- Strzały na bramkę: Całkowita liczba strzałów i strzałów celnych.
- Stałe fragmenty gry: Rzuty wolne, rzuty karne, rzuty rożne wykonane przez drużyny.
- Spalone: Liczba spalonych odnotowanych w meczu.
Bukmacherzy:
- Wyświetlanie aktualnych kursów zaprzyjaźnionych bukmacherów, dzięku udostępnionych
przez nich API.

## 3. Przeglądanie klubu
Lista meczów już rozegranych oraz nadchodzących w sezonie, z opcją przeglądania statystyk i
wyników.

Tabela ligowa (klub w kontekście krajowej ligi): Miejsce drużyny w tabeli ligowej, pokazujące
aktualny status na tle innych drużyn.

Skład klubu: Lista zawodników w drużynie, z informacjami o pozycji, wieku oraz obecnym stanie
zdrowia.

Transfery: Historia transferów klubu, zawierająca zawodników.

## 4. Przeglądanie danych piłkarza
Podstawowe dane osobowe:
- Imię, nazwisko, data urodzenia (aktualny wiek) oraz narodowość.

Pozycja:
- Pozycja zawodnika na boisku (np. napastnik, obrońca).

Obecna drużyna:
- Informacja o obecnej drużynie, do której należy zawodnik.

Historia transferów:
- Szczegółowa historia transferów zawodnika, z datami, drużynami, do których przechodził, i
kwotami transferów.

Historia meczów:
- Przegląd rozegranych meczów zawodnika, wraz ze statystykami meczowymi (np. liczba
bramek, asyst, kartek).

## 5. Artykuły prasowe [implementacja w drugim etapie]

**Przegląd artykułów**: Użytkownicy mogą przeglądać najnowsze artykuły prasowe związane z
meczami, drużynami oraz wydarzeniami w świecie piłki nożnej.

**Kategorie artykułów**: Artykuły będą podzielone na kategorie, takie jak wiadomości, analizy,
wywiady, transfery, czy komentarze ekspertów, co ułatwi użytkownikom znalezienie interesujących
treści.

**Powiadomienia**: Możliwość włączania powiadomień o nowych artykułach dotyczących ulubionych
drużyn.

## 6. Zakładka ulubione
Dodawanie drużyny do ulubionych:
- Użytkownik może dodać wybraną drużynę do zakładki ulubionych, co umożliwia łatwy
dostęp do jej statystyk i nadchodzących meczów.

Powiadomienia o zdarzeniach w meczach:
- Użytkownik może włączyć powiadomienia dla ulubionych drużyn, aby otrzymywać
informacje o kluczowych zdarzeniach (np. gol, kartka) w czasie rzeczywistym.

## 7. Zarządzanie kontem [implementacja w drugim etapie]
Ustawienia powiadomień:
- Użytkownik może skonfigurować powiadomienia o nadchodzących wydarzeniach,
takich jak rozpoczęcie meczu ulubionej drużyny, bramki, czerwone kartki, koniec meczu
oraz inne kluczowe momenty.

Kolorystyka aplikacji: 
- jasna,
- ciemna.

Kursy bukmacherskie:
- pokazywanie kursów w wykazie meczów,
- format walutowy kursów, np. EUR, PLN, USD.

# Wymagania niefunkcjonalne

## 1. Wydajność

Aplikacja powinna zapewniać szybki czas odpowiedzi, nawet przy dużym obciążeniu. To
szczególnie istotne w momentach wysokiej aktywności, takich jak dni rozgrywania popularnych
meczów, kiedy wielu użytkowników korzysta z aplikacji jednocześnie.

Czas odpowiedzi:
- System musi przetwarzać zapytania użytkowników (np. odświeżanie wyniku meczu) w
czasie rzeczywistym, aby zapewnić płynne wrażenia.

Obciążenie serwera:
- Aplikacja powinna być zoptymalizowana do działania przy dużym ruchu sieciowym, aby
zminimalizować ryzyko przeciążeń. Może to wymagać implementacji load balancingu
(równoważenia obciążenia).

## 2. Responsywność

Aplikacja musi działać poprawnie na różnych urządzeniach (smartfony, tablety, komputery
stacjonarne) i obsługiwać różne systemy operacyjne (iOS, Android, Windows, macOS).

Dostosowanie interfejsu:
- Projekt graficzny aplikacji powinien być responsywny, co oznacza automatyczne
dostosowywanie się interfejsu do wielkości ekranu urządzenia, z zachowaniem
przejrzystości i funkcjonalności.

Międzyplatformowość:
- Aplikacja powinna być testowana na różnych urządzeniach i przeglądarkach internetowych,
aby zapewnić spójność wyglądu i funkcjonalności.
- Optymalizacja dla urządzeń mobilnych: Ponieważ użytkownicy mogą korzystać z aplikacji
w różnych warunkach (np. niska prędkość internetu), kluczowe jest zoptymalizowanie
aplikacji pod kątem zużycia danych i szybkości działania.

## 3. Dostępność

Aplikacja powinna być dostępna bez przerw, szczególnie w czasie meczów i innych kluczowych
wydarzeń piłkarskich, aby użytkownicy mieli zawsze dostęp do najnowszych wyników i statystyk

Czas pracy systemu (uptime):
- Aplikacja powinna mieć wysoki wskaźnik dostępności, najlepiej zbliżony do 99,9%, aby
minimalizować czas przestoju, zwłaszcza podczas meczów.

Mechanizmy redundancji:
- Zastosowanie serwerów zapasowych (redundancyjnych), które przejmą działanie w
przypadku awarii głównych serwerów, oraz kopii zapasowych, aby zabezpieczyć dane.

Monitorowanie aplikacji:
- Monitorowanie aplikacji w czasie rzeczywistym pozwoli na szybkie wykrywanie i
reagowanie na problemy związane z dostępnością oraz potencjalne błędy.

# Ograniczenia

Ograniczenia wynikające z dostępnych środków finansowych, które muszą pokryć koszty integracji
z płatnymi API dostarczającymi dane piłkarskie oraz koszty utrzymania serwerów.

Ograniczenia wynikające z dużego natężenia ruchu użytkowników podczas popularnych meczów
wymagają optymalizacji aplikacji oraz wyboru rozwiązań serwerowych, które wspierają
równoważenie obciążenia.

Ograniczenia wynikające z działania systemu obejmują wyłącznie wyświetlanie i przetwarzanie
danych piłkarskich dostarczanych przez zewnętrzne API.


