# Diagram klas

![diagram-klas](https://github.com/user-attachments/assets/ee5d9136-3a88-4db2-a0bb-ae65d8b90f86)

<!---![](https://www.mermaidchart.com/raw/d90fb030-8bd3-41ae-a8bb-943805cc8250?theme=light&version=v0.1&format=svg)-->

# Przypadki testowe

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


# Testy jednostkowe

<details>
<summary>Test dla ClubController.php</summary>

```php
<?php

use Illuminate\Support\Facades\DB;
use App\Models\User;

test('club details page can be rendered', function () {
    $clubId = 1;
    $clubData = (object)[
        'club_id' => $clubId,
        'name' => 'Manchester United',
        'crest' => 'example.png',
        'home_stadium' => 'Old Trafford',
    ];

    // klub
    DB::shouldReceive('table')
        ->with('Clubs')
        ->andReturnSelf();
    DB::shouldReceive('select')->andReturnSelf();
    DB::shouldReceive('where')
        ->with('club_id', $clubId)
        ->andReturnSelf();
    DB::shouldReceive('first')
        ->andReturn($clubData);

    // gracze
    DB::shouldReceive('table')->with('PlayersClubs as pc')->andReturnSelf();
    DB::shouldReceive('join')->andReturnSelf();
    DB::shouldReceive('select')->andReturnSelf();
    DB::shouldReceive('where')->andReturnSelf();
    DB::shouldReceive('get')->andReturn(collect());

    // mecze
    DB::shouldReceive('table')->with('Matches as m')->andReturnSelf();
    DB::shouldReceive('join')->andReturnSelf();
    DB::shouldReceive('select')->andReturnSelf();
    DB::shouldReceive('where')->andReturnSelf();
    DB::shouldReceive('orderBy')->andReturnSelf();
    DB::shouldReceive('paginate')->andReturn(collect());
    DB::shouldReceive('orderByDesc')->andReturnSelf();

    // logowanie 
    $user = User::factory()->create();
    $this->actingAs($user);

    $response = $this->get("/club_details/{$clubId}");

    $response->assertStatus(200);
    $response->assertViewIs('club_details');
    $response->assertViewHas('club', $clubData);
});
```
</details>

![obraz](https://github.com/user-attachments/assets/5a4138b8-4d2e-48ef-aef3-a72aab4d49da)

<details>
<summary>Test dla PlayerController.php</summary>

```php
<?php

use Illuminate\Support\Facades\DB;
use App\Models\User;

test('player details page can be rendered', function () {
    $playerId = 7;
    $playerData = (object)[
        'player_id' => $playerId,
        'name' => 'Cristiano',
        'surname' => 'Ronaldo',
        'age' => 38,
        'nationality' => 'Portugal',
        'position' => 'Forward',
        'photo' => 'ronaldo.png',
    ];

    // piłkarz
    DB::shouldReceive('table')
        ->with('Players')
        ->andReturnSelf();
    DB::shouldReceive('select')->andReturnSelf();
    DB::shouldReceive('where')
        ->with('player_id', $playerId)
        ->andReturnSelf();
    DB::shouldReceive('first')
        ->andReturn($playerData);

    // logowanie
    $user = User::factory()->create();
    $this->actingAs($user);

    $response = $this->get("/player_details/{$playerId}");

    $response->assertStatus(200);
    $response->assertViewIs('player_details');
    $response->assertViewHas('player', $playerData);
});
```
</details>

![Unit_test_for_PlayerController](https://github.com/user-attachments/assets/08e13f8b-93e7-4466-a770-5058bb5724be)
