# Laboratorium 13/13D - PAwChO
**Autor:** Jakub Fus  
**Temat:** Architektura LEMP z phpMyAdmin oraz wykorzystaniem mechanizmu Docker Secrets.
**Sprawozdanie zawiera część obowiązkową oraz dodatkową**

## Architektura rozwiązania
Projekt wdraża stack LEMP (Linux, Nginx, MySQL, PHP-FPM) z dodatkowym interfejsem phpMyAdmin. 
* Zgodnie z wymaganiami zadania, wykorzystano obrazy ze zdefiniowanymi tagami (np. `nginx:1.25-alpine`, `mysql:8.0`).
* Zastosowano segmentację sieciową (`frontend` oraz `backend`).
* **Wszystkie dane wrażliwe** (hasła, nazwy baz, nazwy użytkowników) zostały odizolowane od pliku `docker-compose.yml` za pomocą mechanizmu `secrets`. Zmienne środowiskowe z sufiksem `_FILE` odczytują wartości bezpośrednio z bezpiecznej ścieżki wewnątrz kontenera (`/run/secrets/...`).

## Uzasadnienie wyboru sieci dla phpMyAdmin
Serwer phpMyAdmin został podłączony do dwóch sieci: `backend` oraz `frontend`.
**Uzasadnienie:**
1. **Sieć `backend`**: Jest absolutnie niezbędna, ponieważ phpMyAdmin musi komunikować się bezpośrednio z kontenerem bazy danych MySQL, który został celowo odizolowany w bezpiecznej sieci backendowej.
2. **Sieć `frontend`**: Skoro phpMyAdmin to aplikacja webowa udostępniająca graficzny interfejs dla użytkownika z zewnątrz (mapowanie portu 6001), dobrą praktyką architektoniczną jest przypisanie punktów styku z użytkownikiem końcowym do warstwy frontendowej (analogicznie do zachowania serwera Nginx).

## Przebieg wykonania zadania

1. **Stworzenie struktury oraz plików .txt zawierających dane oraz secrety**
<img width="1126" height="272" alt="Zrzut ekranu 2026-06-11 130305NOWE" src="https://github.com/user-attachments/assets/e7c17779-255d-48ca-acd5-20fbbb9e9c9b" />

2. **Stworzenie pliku konfiguracyjnego servera nginx**
<img width="1230" height="720" alt="Zrzut ekranu 2026-06-11 130418" src="https://github.com/user-attachments/assets/9fa6a3bb-7acd-4c05-b3ea-8cbe6af9420f" />

3. **Uruchomienie aplikacji**
Komenda: `docker compose up -d`
Weryfikacja `docker compose ps`
<img width="1120" height="220" alt="image" src="https://github.com/user-attachments/assets/37ba2918-8374-4e31-ad57-b9b8943a65eb" />


**Dowody poprawnego działania:**
1. **Strona startowa PHP:** Wysłanie zapytania na port Nginxa (`curl -I localhost:4001`) zwraca poprawne nagłówki i uruchamia skrypt `index.php` zawierający instrukcję `phpinfo()`.
<img width="389" height="134" alt="image" src="https://github.com/user-attachments/assets/e1a2bd21-9f61-45e4-9da1-9e4359d850bf" />
   
2. **Baza danych:** Interfejs phpMyAdmin jest dostępny pod adresem `localhost:6001`. Logowanie za pomocą poświadczeń wstrzykniętych z pliku `db_root_password.txt` przebiega pomyślnie, a automatycznie zainicjowana testowa baza z pliku `db_name.txt` jest widoczna w systemie.
<img width="1204" height="1355" alt="Zrzut ekranu 2026-06-11 130618" src="https://github.com/user-attachments/assets/09814d54-b56a-4070-838c-04bbc7d24c89" />

<img width="713" height="639" alt="Zrzut ekranu 2026-06-11 130656" src="https://github.com/user-attachments/assets/dd32c59f-59f0-4074-8b39-88c60f033b0a" />
