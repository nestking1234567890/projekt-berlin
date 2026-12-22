# Projekt Berlin

**Aktualna wersja:** `v0.0.9`

Taktyczna strzelanka top-down CQB utrzymana w surowej, monochromatycznej estetyce noir, stworzona na silniku **LÖVE 11.5**. Szybkie starcia w ciasnych pomieszczeniach, walka na zasadzie **1 HP** w Kampanii, wsparcie dla gry wieloosobowej oraz pełna obsługa PC, Linuxa, konsol przenośnych i Androida.

---

## Pobieranie (`v0.0.9`)

| Platforma | Bezpośredni link | Uwagi |
| :--- | :--- | :--- |
| **Android** | [ProjektBerlin_Android.apk](https://github.com/nestking1234567890/projekt-berlin/releases/latest/download/ProjektBerlin_Android.apk) | Edytor układu dotykowego + auto-obsługa padów Bluetooth |
| **Windows (64-bit)** | [ProjektBerlin_Windows.zip](https://github.com/nestking1234567890/projekt-berlin/releases/latest/download/ProjektBerlin_Windows.zip) | Wypakuj cały folder i uruchom `ProjektBerlin.exe` |
| **Linux (64-bit)** | [ProjektBerlin_Linux.AppImage](https://github.com/nestking1234567890/projekt-berlin/releases/latest/download/ProjektBerlin_Linux.AppImage) | Nadaj `chmod +x` i uruchom |
| **LÖVE 11.5 / Handheldy** | [ProjektBerlin.love](https://github.com/nestking1234567890/projekt-berlin/releases/latest/download/ProjektBerlin.love) | Wymaga silnika LÖVE 11.5 (m.in. TrimUI Smart Pro S) |

Wszystkie wydania i lista zmian: [Releases](https://github.com/nestking1234567890/projekt-berlin/releases)

---

## Główne elementy gry

* **Kampania `TAKT-09` (5 Rozdziałów):** ciasne mikropokoje CQB z zasadą 1 HP, timerem startującym przy pierwszym ruchu i zróżnicowanymi przeciwnikami (pistolety, noże, strzelby, SMG).
* **Tryby rozgrywki:** szybkie mecze z botami, **Online / LAN**, Centrum Szkoleniowe z Szafą Zbrojowni oraz wbudowany Kreator Map.
* **Sterowanie mobilne i pady Bluetooth:** w pełni konfigurowalny **edytor układu dotykowego** z testowaniem na żywo w Centrum Szkoleniowym, 3 tryby strzału (`PUŚĆ`, `GAŁKA`, `PRZYCISK`), niezależna blokada gałek, 3-poziomowe wspomaganie celowania oraz automatyczne przełączanie na pady Bluetooth.
* **Przedmioty taktyczne:** `Epinefryna` (spowolnienie czasu w grze solo i Kampanii) oraz `Morfina` (tymczasowy bufor obrażeń dostępny również w Online i LAN).
* **Archiwum `APARAT`:** galeria Polaroidów z wygranych meczów oraz automatycznie zapisywane klipy z rekordowych przejść pokoi w Kampanii.
* **Wbudowany odtwarzacz MP3:** obsługa własnej playlisty zsynchronizowanej z tempem rozgrywki w Kampanii.
* **Dopasowanie do sprzętu:** skalowanie interfejsu (`AUTO`, `x1–x4`) oraz 6-stopniowa optymalizacja grafiki (`ZEROWA` → `BARDZO WYSOKA` + `WŁASNA`).

---

## Jak uruchomić

### Android
1. Pobierz `ProjektBerlin_Android.apk` bezpośrednio na telefon.
2. Otwórz plik i zezwól na instalację z tego źródła.
3. W `USTAWIENIA -> STEROWANIE` znajdziesz ściągawkę dotykową, wybór trybu strzału (`PUŚĆ` / `GAŁKA` / `PRZYCISK`), wspomaganie celowania oraz przycisk **UKŁAD DOTYKOWY** do własnego ustawienia gałek i przycisków. Podłączenie pada Bluetooth automatycznie ukrywa nakładkę dotykową.

### Windows
1. Pobierz i rozpakuj `ProjektBerlin_Windows.zip` (nie uruchamiaj pliku ze środka archiwum).
2. Uruchom `ProjektBerlin.exe`. Jeśli pojawi się komunikat Windows SmartScreen, kliknij *Więcej informacji → Uruchom mimo to*.

### Linux
```bash
chmod +x ProjektBerlin_Linux.AppImage
./ProjektBerlin_Linux.AppImage
```

---

## Aktualizacje

* **Windows / Linux:** gra posiada wbudowany updater — po wyjściu nowej wersji wystarczy uruchomić grę i kliknąć **ZAKTUALIZUJ TERAZ**.
* **Android:** pobierz najnowszą paczkę `ProjektBerlin_Android.apk` ze strony wydań (lub przez przycisk aktualizacji w grze, jeśli jest dostępny) i zainstaluj jako aktualizację bez odinstalowywania gry — zapisy i nagrania zostaną zachowane.
