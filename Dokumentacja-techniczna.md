# Implementacja zaplanowanych mechanizmów zapewniających bezpieczeństwo w praktyce

## 1. Szyfrowanie haseł

Do szyfrowania haseł użytkowników wykorzystano klasę `Hash`, dostarczaną przez Laravel. Podczas rejestracji nowe hasło użytkownika jest haszowane z użyciem funkcji `Hash::make()`, co zapewnia jego bezpieczeństwo w bazie danych:

```PHP
use Illuminate\Support\Facades\Hash;

$user->password = Hash::make($request->password);
```

Takie podejście uniemożliwia przechowywanie haseł w formie jawnej i chroni je nawet w przypadku potencjalnego wycieku danych.

## 2. HTTPS
W celu zapewnienia poufności przesyłanych danych, aplikacja została przygotowana do pracy w środowisku HTTPS. W pliku konfiguracyjnym `.env` ustawiono wartość `APP_URL=https://GolInfo.com`, a na serwerze produkcyjnym wdrożono certyfikat SSL, np. przy użyciu Let's Encrypt. Dzięki temu cała komunikacja między klientem a serwerem odbywa się w sposób szyfrowany.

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