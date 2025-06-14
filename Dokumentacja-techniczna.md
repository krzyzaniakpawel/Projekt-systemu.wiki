# Diagram wdrożeń

![diagram-wdrozen](https://github.com/user-attachments/assets/a9a73555-a77b-4bd5-a470-84db320168a5)

# Diagram komponentów

![diagram-komponentow](https://github.com/user-attachments/assets/7b50c7fe-9747-4d30-a6c5-7bc2b38cbf9e)

# Instalacja i konfiguracja

## 1. Pobranie repozytorium

Sklonuj repozytorium na swój komputer:

```php
git clone https://github.com/twoj-uzytkownik/twoje-repozytorium.git
cd twoje-repozytorium
```

## 2. Instalacja zależności PHP

Zainstaluj zależności projektu za pomocą Composera:

```php
composer install
```

## 3. Konfiguracja pliku środowiskowego

Skopiuj plik `.env.example` do `.env` (jeśli nie istnieje) lub skonfiguruj istnieący `.env` zgodnie z wymaganiami projektu:

```php
cp .env.example .env
```

Ustaw odpowiednie dane dostępowe do bazy danych i inne ustawienia w pliku `.env`.

## 4. Wygenerowanie klucza aplikacji

Wygeneruj klucz aplikacji Laravel:

```php
php artisan key:generate
```

## 5. Migracje bazy danych

Wykonaj migracje, aby utworzyć wymagane tabele w bazie danych:

```php
php artisan migrate
```

## 6. Uruchomienie aplikacji

Uruchom lokalny serwer deweloperski:

```php
php artisan serve
```

Aplikacja będzie dostępna pod adresem: http://localhost:8000

---

**Uwaga:**
Jeśli korzystasz z bazy Oracle, upewnij się, że masz zainstalowane odpowiednie rozszerzenia PHP oraz skonfigurowane połączenie z bazą danych.
W razie problemów z zależnościami lub konfiguracją środowiska sprawdź oficjalną dokumentację Laravel oraz dokumentację sterownika Oracle dla PHP.

# Implementacja zaplanowanych mechanizmów zapewniających bezpieczeństwo w praktyce

## 1. Szyfrowanie haseł

Do szyfrowania haseł użytkowników wykorzystano klasę `Hash`, dostarczaną przez Laravel. Podczas rejestracji nowe hasło użytkownika jest haszowane z użyciem funkcji `Hash::make()`, co zapewnia jego bezpieczeństwo w bazie danych:

```PHP
use Illuminate\Support\Facades\Hash;

$user->password = Hash::make($request->password);
```

Takie podejście uniemożliwia przechowywanie haseł w formie jawnej i chroni je nawet w przypadku potencjalnego wycieku danych.

## 2. HTTPS
W celu zapewnienia poufności przesyłanych danych, aplikacja została przygotowana do pracy w środowisku HTTPS. W pliku konfiguracyjnym `.env` ustawiono wartość `APP_URL=https://projekt-systemu-1.onrender.com/`, a na serwerze produkcyjnym wdrożono certyfikat SSL, np. przy użyciu Let's Encrypt. Dzięki temu cała komunikacja między klientem a serwerem odbywa się w sposób szyfrowany.

Dodatkowo, w celu wymuszenia użycia protokołu HTTPS w środowisku produkcyjnym, w pliku `AppServiceProvider.php` dodano odpowiedni zapis:

```PHP
public function boot(): void
{
    if (app()->environment('production')) {
        URL::forceScheme('https');
    }
}
```

Rozwiązanie to sprawia, że wszystkie generowane adresy URL będą używać protokołu HTTPS, co zapobiega przypadkowemu przesyłaniu danych w sposób nieszyfrowany.

## 3. Uwierzytelnianie i autoryzacja

Laravel Breeze dostarcza gotowy system rejestracji i logowania użytkowników wraz z odpowiednią walidacją danych. Proces uwierzytelniania oraz sesje użytkowników są obsługiwane automatycznie, co pozwala na bezpieczne zarządzanie dostępem do zasobów aplikacji.

## 4. Walidacja i sanityzacja danych

Dane przesyłane przez użytkownika są walidowane już na etapie rejestracji. W pliku `RegisteredUserController.php` zastosowano walidację przy użyciu metody `validate()`, która zapewnia kontrolę poprawności i bezpieczeństwa danych wejściowych:

```PHP
$request->validate([
    'name' => ['required', 'string', 'max:255'],
    'email' => ['required', 'string', 'lowercase', 'email', 'max:255', 'unique:'.User::class],
    'password' => ['required', 'confirmed', Rules\Password::defaults()],
]);
```

Walidacja obejmuje między innymi wymagane pola, maksymalne długości oraz unikalność adresu e-mail.