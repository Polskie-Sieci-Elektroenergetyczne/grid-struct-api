# Changelog

W tym pliku znajdują się informacje o nowych, zmienionych lub poprawionych definicjach w specyfikacjach API. Dotyczy to również zmian w dokumentacji

Format logu zmian zgodnie z [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [1.1.0] - 2026-12-30

### Dodano
- Operacje dla Zakładu Wytwarzania Energii (ZWE): rejestracja, aktualizacja i odczyt danych.
- Operacje słownikowe: lista słowników, wartości wybranego słownika, podobszary oraz słowniki typów paliwa i technologii.
- Parametry regulacji napięcia i mocy biernej MWE dla kierunku poboru i generacji.
- Powiązanie pola z szynami i mostkami.
- Szerszy zakres danych zwracanych przy odczycie, m.in. dla MWE i MEE.
- Odpowiedzi `401` (brak uwierzytelnienia) i `403` (brak uprawnień) dla wszystkich operacji.

### Zmieniono
- Uwierzytelnianie: token JWT zastąpiono certyfikatem klienta (mTLS).
- Statusy zgłoszeń (`restSubmitStatus`): ujednolicono z wartościami pola `currentStatus`.
- Wymagalność danych w zgłoszeniach MWE, rozdzielni, transformatora, linii elektroenergetycznej i linii wyprowadzenia mocy.
- Aktualizacja MEE: zgłoszenie może zawierać wyłącznie aktualizowane grupy parametrów.
- Zabezpieczenia MWE i MEE: wymagany zakres nastaw oraz wartości skutku działania (`ALARM`, `SHUTDOWN`).
- Zabezpieczenia napięciowe MWE: nazwy pól dostosowano do rodzaju zabezpieczenia; nazwy z wersji 1.0.0 są nadal przyjmowane.
- Transformator: typ (`typeId`) i funkcję (`functionId`) podaje się w zgłoszeniach jako kod tekstowy zamiast identyfikatora.
- Zdalne sterowanie MWE i MEE: ujednolicono wartości pola wskazującego ośrodek sterowania (`centFromWhichRemCtrl`).
- Pole z wyposażeniem: określono maksymalną liczbę przekładników i uzwojeń.

### Usunięto
- Kategorie źródła energii pierwotnej „Inne” i „Hybrydy” w danych MWE.
- Identyfikator użytkownika (`userId`) w zgłoszeniu rejestracji MWE.

### Dokumentacja
- Opisy statusów zgłoszeń, kategorii źródła energii i parametru `entityId`.
- Poprawki błędów literowych w opisach pól.

## [1.0.0] - 2026-11-09

### Dodano
- entityId jako wymaganą część URL do identyfikacji zgłaszającego
- opisy słowne wartości słownikowych
- obsługę wysyłania plików
- warunki przyłączenia
- obsługę korekty
- endpointy do pobierania danych na konkretną datę - pod zgłoszenia strukturalne
- link do pobrania zgłoszenia w odpowiedzi na status

### Zmieniono
- Wymagalność pól w CR ES oprócz stacji - usunięto wymaganie nazwy oraz kodu (są nadawane przez PSE)
- Wymagalność zakładek w rejestracji oraz aktualizacji

### Naprawiono

### Dokumentacja
- opis entityId i jego wymagania
- dodano opisy słowne wartości słownikowych


## [1.0.0-beta] - 2026-04-14

### Dodano

### Zmieniono
- Endpointy zgłoszeń strukturalnych MEE
- Endpointy zgłoszeń rejestracyjncyh MEE

### Naprawiono

### Dokumentacja
- Aktualizacja endpointów związanych z rejestracją MEE
- Aktualizacja endpointów związanych ze zgłoszeniami strukturalnymi MEE

## [1.0.0-alpha] - 2025-12-18

Wersja inicjalna

[Unreleased]: https://github.com/Polskie-Sieci-Elektroenergetyczne/grid-struct-api/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/Polskie-Sieci-Elektroenergetyczne/grid-struct-api/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/Polskie-Sieci-Elektroenergetyczne/grid-struct-api/releases/tag/v1.0.0
[1.0.0-beta]: https://github.com/Polskie-Sieci-Elektroenergetyczne/grid-struct-api/releases/tag/v1.0.0-beta
[1.0.0-alpha]: https://github.com/Polskie-Sieci-Elektroenergetyczne/grid-struct-api/releases/tag/v1.0.0-alpha
