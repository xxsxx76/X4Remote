# X4 Remote

Aplikacja na Androida do podglądu i obsługi drukarek 3D z Klipperem (Moonraker + Mainsail), w domu i zdalnie przez Tailscale. Powstała do własnego użytku: każdy użytkownik ma na swoim telefonie własną listę drukarek.

**Wersja:** numer (`versionName`) widać obok nazwy na ekranie głównym i w menu ⋮ → Aktualizacje.

## Funkcje

### Ekran główny
Każda drukarka ma swoją kartę (zakładki, przesuwanie palcem między drukarkami, zakładka wszystkich drukarek i wszystkich kamer). Aplikacja otwiera się na ostatnio wybranej zakładce. Drukarki online są na górze, offline pokazują tylko nazwę i status. Karta zawiera:
- stan: drukuje, pauza, zakończony, anulowany, błąd Klippera, bezczynny, offline,
- **PAUZA / WZNÓW** i **STOP** (z potwierdzeniem) nad kamerą,
- podgląd kamery na żywo (dotknięcie otwiera pełny ekran), który można wyłączyć osobno dla każdej drukarki,
- nazwę pliku, procent i pasek postępu (jak „File position (relative)” w Mainsail),
- **numer warstwy** („Warstwa: 57/230”): z danych slicera, a gdy ich nie ma, wyliczony z metadanych pliku (`layer_count`, wysokość warstwy) i aktualnej wysokości Z,
- pozostały czas i przewidywaną godzinę zakończenia,
- temperatury dyszy i stołu,
- suwaki prędkości, przepływu i wentylatora; przy prędkości i przepływie okrągła strzałka przywraca 100%.

### Dolny pasek
Cztery przyciski: **TEMP.**, **RUCH**, **FILAMENT**, **PLIKI**.

- **TEMP.** – tabela jak w Mainsail: dysza, stół, HOST i MCU (stan z mocą grzania, temperatura bieżąca i edytowalna docelowa), edytowalne szybkie nagrzewanie (presety) i wykres temperatur. Limity: dysza 300°C, stół 120°C.
- **RUCH** – okrągłe kółko sterowania osiami X/Y z przyciskiem HOME pośrodku, małe przyciski Z+/Z−, kamera z własnym przełącznikiem, a na dole korekta **Z offset**.
- **FILAMENT** – ładowanie i wyjmowanie filamentu: wybór kierunku, długości i prędkości oraz temperatury (pole z bieżącą wartością i przyciski PLA / PETG / ABS / TPU, edytowalne długim przytrzymaniem). Aplikacja nie pozwala ruszać zimną dyszą. Przycisk **Szybkie wycofanie** (parametry edytowalne długim przytrzymaniem) działa bez potwierdzenia, także podczas pauzy, ale nie w trakcie druku.
- **PLIKI** – pliki G-code i historia wydruków z wyszukiwaniem oraz ponownym uruchomieniem wydruku.

### Menu ⋮
Konsola drukarki, Mainsail w aplikacji, przełączanie podglądu kamer, lista drukarek, **Aktualizacje** i WYJŚCIE.

### Połączenie
| Tryb | Działanie |
|---|---|
| AUTO | Lokalnie, gdy choć jedna drukarka odpowiada. Bez dostępu do sieci drukarek włącza Tailscale, a po powrocie rozłącza VPN, który sam włączył. |
| LOKALNIE | Tylko adresy lokalne. Rozłącza VPN. |
| ZDALNIE | Tylko przez Tailscale, także w domu. |

Tryb ręczny wraca do AUTO po wyjściu lub nowym uruchomieniu aplikacji.

### Komunikaty z makr Klippera
Tekst zaczynający się od `APP:` pojawia się w aplikacji jako linia komunikatu, okno i powiadomienie, bez znacznika. Komunikat można zamknąć ✕ i wygasa sam po 15 minutach. Przycisk **OK** zamyka okno, a **WZNÓW** (przy pauzie) po potwierdzeniu wznawia wydruk.

Przykład zmiany filamentu:

```
[gcode_macro T7]
gcode:
    {action_respond_info("APP: Zmiana koloru - filament 8")}
    {% for i in range(8) %}
        M300 S1200 P200
        {% if i < 7 %} G4 P120 {% endif %}
    {% endfor %}
    PAUSE
```

Komunikaty wysłane, zanim aplikacja zaczęła nasłuchiwać drukarki, nie są pokazywane.

### Alerty i praca w tle
- Powiadomienia o zakończeniu wydruku (ze zdjęciem z kamery), pauzie i błędzie Klippera.
- Stałe powiadomienie ze statusem i postępem wydruku.
- **Widżet** na ekranie głównym telefonu ze statusem drukarki.
- Odświeżanie w tle co około 10 s podczas druku i co około 60 s w pozostałym czasie.

### Aktualizacje z GitHuba
Aplikacja sprawdza wydania (Releases) wskazanego publicznego repozytorium: przy starcie (najwyżej raz na 12 godzin) i na żądanie z menu ⋮ → Aktualizacje. Po wybraniu „Aktualizuj” pobiera APK i otwiera instalator Androida. Android zawsze prosi o potwierdzenie instalacji, a przy pierwszej aktualizacji trzeba też raz zezwolić aplikacji na instalowanie z tego źródła.

Repozytorium wpisuje się w Aktualizacje → „Zmień repozytorium” w formie `login/nazwa`.
## Instalacja
1. Pobierz plik `.apk` z najnowszego wydania (zakładka **Releases** po prawej stronie tego repozytorium).
2. Otwórz go na telefonie i zezwól na instalację z tego źródła, gdy Android o to zapyta.
3. Kolejne wersje aplikacja zainstaluje sama (Aktualizacje w menu ⋮).

Kod źródłowy nie jest publikowany; to repozytorium zawiera tylko gotową aplikację.

## Wymagania
- Android 8.0 (API 26) lub nowszy.
- Drukarki z Klipperem, Moonrakerem i Mainsail.
- Do pracy zdalnej: Tailscale zainstalowany i zalogowany na telefonie, drukarki w tej samej sieci Tailscale.
- Moonraker musi przyjmować polecenia od telefonu (`trusted_clients` w `moonraker.conf`).
- Sterowanie światłem i innymi funkcjami zależy od makr w konfiguracji drukarki (np. `GANTRY_LIGHT_ON/OFF/SWITCH`).

## Pierwsze uruchomienie
1. Zezwól na powiadomienia.
2. Otwórz **Lista drukarek** i dodaj drukarki: nazwa, adres lokalny (np. `http://192.168.1.20`) i adres Tailscale (np. `http://100.x.y.z`).
3. Wróć na ekran główny i sprawdź, czy status to **Połączenie: LOKALNE**.
4. Dla pewniejszych alertów ustaw dla aplikacji baterię na „bez ograniczeń”.

## Dobrze wiedzieć
- **WYJŚCIE** wyłącza monitoring i alerty oraz rozłącza Tailscale. Aby dostawać alerty, tylko zminimalizuj aplikację.
- Usunięcie aplikacji z listy ostatnich także wyłącza monitoring.
- Numer warstwy zależy od danych w pliku G-code (slicer) i może się nie pokazać, jeśli ich nie ma.
- Pozostały czas to przybliżenie i może różnić się od Mainsail.
- Kilka kamer na żywo przez dane komórkowe zużywa dużo transferu.
- Android lub Tailscale mogą opóźniać działania w tle.
- Połączenia z drukarkami używają `http://`. Nie wystawiaj drukarek do internetu; zdalnie korzystaj z Tailscale.
- Aplikacja nie ma wersji na Android Auto.
