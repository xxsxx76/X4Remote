# X4 Remote

**[Polski](#polski) · [English](#english)**

---

## Polski

Aplikacja na Androida do podglądu i obsługi drukarek 3D z Klipperem (Moonraker + Mainsail), w domu i zdalnie przez Tailscale. Powstała do własnego użytku: każdy użytkownik ma na swoim telefonie własną listę drukarek.

**Wersja:** numer (`versionName`) widać obok nazwy na ekranie głównym i w menu ⋮ → Aktualizacje.

### Funkcje

#### Ekran główny
Każda drukarka ma swoją kartę wybieraną zakładkami u góry (są też zakładki wszystkich drukarek i wszystkich kamer). Wszystko przełącza się przyciskami, bez przesuwania palcem. Aplikacja otwiera się na ostatnio wybranej zakładce. Drukarki online są na górze, offline pokazują tylko nazwę i status. Karta zawiera:
- stan: drukuje, pauza, zakończony, anulowany, błąd Klippera, bezczynny, offline,
- **PAUZA / WZNÓW** i **STOP** (z potwierdzeniem) nad kamerą,
- podgląd kamery na żywo (dotknięcie otwiera pełny ekran), który można wyłączyć osobno dla każdej drukarki,
- przycisk **Światło** (przełącza światło makrem `GANTRY_LIGHT_SWITCH`; gdy go nie ma, a są `GANTRY_LIGHT_ON/OFF`, pyta, czy włączyć czy wyłączyć) i przycisk **MAKRA**,
- nazwę pliku, procent i pasek postępu (jak „File position (relative)” w Mainsail),
- **numer warstwy** w osobnej linii („Warstwa: 57/230”): z danych slicera, a gdy ich nie ma, wyliczony z metadanych pliku (`layer_count`, wysokość warstwy) i aktualnej wysokości Z; zaczyna liczyć dopiero, gdy drukarka zaczęła wytłaczać,
- w następnej linii pozostały czas i godzina zakończenia („Pozostało: 2h 10min · koniec ok. 22:40”),
- miniaturę modelu (jeśli slicer zapisał ją w pliku G-code),
- temperatury dyszy i stołu,
- prędkość, przepływ i wentylator jako przyciski „− wartość +”: plus i minus zmieniają o 5%, dotknięcie wartości pozwala wpisać liczbę, a okrągła strzałka przy prędkości i przepływie przywraca 100%.

#### Dolny pasek
Cztery przyciski: **TEMP.**, **RUCH**, **FILAMENT**, **PLIKI**.

- **TEMP.** – tabela jak w Mainsail: dysza, stół, HOST i MCU (stan z mocą grzania, temperatura bieżąca i edytowalna docelowa), edytowalne szybkie nagrzewanie (presety) i wykres temperatur. Limity: dysza 300°C, stół 120°C.
- **RUCH** – okrągłe kółko sterowania osiami X/Y z przyciskiem HOME pośrodku, małe przyciski Z+/Z−, kamera z własnym przełącznikiem, a na dole korekta **Z offset**.
- **FILAMENT** – ładowanie i wyjmowanie filamentu: wybór kierunku, długości i prędkości oraz temperatury (pole z bieżącą wartością i przyciski PLA / PETG / ABS / TPU, edytowalne długim przytrzymaniem). Aplikacja nie pozwala ruszać zimną dyszą. Przycisk **Szybkie wycofanie** (parametry edytowalne długim przytrzymaniem) działa bez potwierdzenia, także podczas pauzy, ale nie w trakcie druku.
- **PLIKI** – pliki G-code z miniaturami modeli i historia wydruków z wyszukiwaniem oraz ponownym uruchomieniem wydruku.
- **MAKRA** (przycisk na karcie drukarki, obok światła) – podgląd kamery z własnym przełącznikiem i przyciski wybranych makr Klippera. „Wybierz makra” otwiera listę wszystkich makr drukarki z wyszukiwarką; wybór zapamiętuje się osobno dla każdej drukarki. Makra zaczynające się od `_` są ukryte. Przed uruchomieniem aplikacja domyślnie pyta o potwierdzenie (można to wyłączyć w oknie wyboru).

#### Menu ⋮
Konsola drukarki (ostatnie polecenia jako przyciski; długie przytrzymanie usuwa je z listy), panel WWW drukarki (Mainsail lub Fluidd, w aplikacji), lista drukarek, **Aktualizacje**, **Język / Language** i WYJŚCIE.

#### Język
Aplikacja jest po polsku i po angielsku. Domyślnie używa języka telefonu (polski albo angielski), a w menu ⋮ → „Język / Language” można wybrać go ręcznie. Teksty komunikatów z drukarki i Klippera pozostają w oryginale.

#### Połączenie
| Tryb | Działanie |
|---|---|
| AUTO | Lokalnie, gdy choć jedna drukarka odpowiada. Bez dostępu do sieci drukarek włącza Tailscale, a po powrocie rozłącza VPN, który sam włączył. |
| LOKALNIE | Tylko adresy lokalne. Rozłącza VPN. |
| ZDALNIE | Tylko przez Tailscale, także w domu. |

Tryb ręczny wraca do AUTO po wyjściu lub nowym uruchomieniu aplikacji.

#### Komunikaty z makr Klippera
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

#### Alerty i praca w tle
- Powiadomienia o zakończeniu wydruku (ze zdjęciem z kamery), pauzie i błędzie Klippera.
- Stałe powiadomienie ze statusem i postępem wydruku.
- **Widżet** na ekranie głównym telefonu ze statusem drukarki.
- Odświeżanie w tle co około 10 s podczas druku i co około 60 s w pozostałym czasie.

#### Aktualizacje z GitHuba
Aplikacja sprawdza wydania (Releases) wskazanego publicznego repozytorium: przy starcie (najwyżej raz na 12 godzin) i na żądanie z menu ⋮ → Aktualizacje. Po wybraniu „Aktualizuj” pobiera APK i otwiera instalator Androida. Android zawsze prosi o potwierdzenie instalacji, a przy pierwszej aktualizacji trzeba też raz zezwolić aplikacji na instalowanie z tego źródła.

Aplikacja ma domyślnie ustawione to repozytorium (`xxsxx76/X4Remote`), więc nic nie trzeba wpisywać. Można je zmienić w menu ⋮ → Aktualizacje → „Zmień repozytorium” (format `login/nazwa`).

### Instalacja
1. Pobierz plik `.apk` z najnowszego wydania (zakładka **Releases** po prawej stronie tego repozytorium).
2. Otwórz go na telefonie i zezwól na instalację z tego źródła, gdy Android o to zapyta.
3. Kolejne wersje aplikacja zainstaluje sama (Aktualizacje w menu ⋮).

Kod źródłowy nie jest publikowany; to repozytorium zawiera tylko gotową aplikację.

### Wymagania
- Android 8.0 (API 26) lub nowszy.
- Drukarki z Klipperem i Moonrakerem (panel WWW: Mainsail lub Fluidd).
- Do pracy zdalnej: Tailscale zainstalowany i zalogowany na telefonie, drukarki w tej samej sieci Tailscale.
- Moonraker musi przyjmować polecenia od telefonu (`trusted_clients` w `moonraker.conf`).
- Sterowanie światłem i innymi funkcjami zależy od makr w konfiguracji drukarki (np. `GANTRY_LIGHT_ON/OFF/SWITCH`).

### Pierwsze uruchomienie
1. Zezwól na powiadomienia.
2. Otwórz **Lista drukarek** i dodaj drukarki: nazwa, adres lokalny (np. `http://192.168.1.20`) i adres Tailscale (np. `http://100.x.y.z`).
3. Wróć na ekran główny i sprawdź, czy status to **Połączenie: LOKALNE**.
4. Dla pewniejszych alertów ustaw dla aplikacji baterię na „bez ograniczeń”.

### Dobrze wiedzieć
- **WYJŚCIE** wyłącza monitoring i alerty oraz rozłącza Tailscale. Aby dostawać alerty, tylko zminimalizuj aplikację.
- Usunięcie aplikacji z listy ostatnich także wyłącza monitoring.
- Numer warstwy zależy od danych w pliku G-code (slicer) i może się nie pokazać, jeśli ich nie ma.
- Pozostały czas to przybliżenie i może różnić się od Mainsail.
- Kilka kamer na żywo przez dane komórkowe zużywa dużo transferu.
- Android lub Tailscale mogą opóźniać działania w tle.
- Połączenia z drukarkami używają `http://`. Nie wystawiaj drukarek do internetu; zdalnie korzystaj z Tailscale.
- Aplikacja nie ma wersji na Android Auto.

---

## English

Android app for monitoring and controlling 3D printers running Klipper (Moonraker + Mainsail), at home and remotely over Tailscale. It was built for personal use: every user keeps their own printer list on their phone.

**Version:** the version number is shown next to the app name on the main screen and in menu ⋮ → Updates.

### Features

#### Main screen
Each printer has its own card, selected with the tabs at the top (there are also tabs for all printers and for all cameras). Everything is switched with buttons; there is no swiping between screens. The app opens on the last selected tab. Online printers are listed first, offline ones show only their name and status. A card contains:
- state: printing, paused, complete, cancelled, Klipper error, idle, offline,
- **PAUSE / RESUME** and **STOP** (with confirmation) above the camera,
- a live camera view (tap to open full screen) that can be switched off for each printer separately,
- a **Light** button (toggles the light with the `GANTRY_LIGHT_SWITCH` macro; if it is missing but `GANTRY_LIGHT_ON/OFF` exist, it asks whether to turn it on or off) and a **MACROS** button,
- file name, percentage and a progress bar (like "File position (relative)" in Mainsail),
- the **layer number** on its own line ("Layer: 57/230"): taken from the slicer data, or, when it is missing, calculated from the file metadata (`layer_count`, layer height) and the current Z height; counting starts only when the printer has begun extruding,
- on the next line the remaining time and the finish time ("Remaining: 2h 10min · ends ~22:40"),
- a thumbnail of the model (if the slicer stored one in the G-code file),
- nozzle and bed temperatures,
- speed, flow and fan as "− value +" buttons: plus and minus change the value by 5%, tapping the value lets you type a number, and the round arrow next to speed and flow resets them to 100%.

#### Bottom bar
Four buttons: **TEMP.**, **MOTION**, **FILAMENT**, **FILES**.

- **TEMP.** – a table like in Mainsail: nozzle, bed, HOST and MCU (state with heating power, current temperature and editable target), editable quick-heat presets (PLA, PETG, ABS, TPU) and a temperature chart. Limits: nozzle 300°C, bed 120°C.
- **MOTION** – a round control wheel for the X/Y axes with a HOME button in the middle, small Z+/Z− buttons, a camera with its own switch and the **Z offset** adjustment at the bottom.
- **FILAMENT** – loading and unloading filament: choose direction, length, speed and temperature (a field with the current value and PLA / PETG / ABS / TPU buttons, editable with a long press). The app does not let you move filament with a cold nozzle. The **Quick retract** button (parameters editable with a long press) works without confirmation, also while paused, but not while printing.
- **FILES** – G-code files with model thumbnails and print history with search and the ability to start a print again.
- **MACROS** (button on the printer card, next to the light) – a camera preview with its own switch and buttons for the Klipper macros you choose. "Choose macros" opens a list of all the printer's macros with search; the selection is remembered per printer. Macros starting with `_` are hidden. By default the app asks for confirmation before running one (this can be switched off in the selection window).

#### Menu ⋮
Printer console (recent commands as buttons; a long press removes one from the list), the printer's web interface (Mainsail or Fluidd, inside the app), printer list, **Updates**, **Language** and EXIT.

#### Language
The app is available in Polish and English. By default it uses the phone language (Polish or English), and you can choose the language manually in menu ⋮ → "Język / Language". Messages coming from the printer and Klipper stay in their original language.

#### Connection
| Mode | Behaviour |
|---|---|
| AUTO | Local when at least one printer answers. Without access to the printers' network it turns Tailscale on, and when you return it disconnects the VPN it started itself. |
| LOCAL | Local addresses only. Disconnects the VPN. |
| REMOTE | Tailscale only, also at home. |

A manual mode returns to AUTO after exiting or restarting the app.

#### Messages from Klipper macros
Text starting with `APP:` appears in the app as a message line, a dialog and a notification, without the prefix. The message can be dismissed with ✕ and expires on its own after 15 minutes. **OK** closes the dialog, and **RESUME** (while paused) resumes the print after confirmation.

Filament change example:

```
[gcode_macro T7]
gcode:
    {action_respond_info("APP: Color change - filament 8")}
    {% for i in range(8) %}
        M300 S1200 P200
        {% if i < 7 %} G4 P120 {% endif %}
    {% endfor %}
    PAUSE
```

Messages sent before the app started listening to the printer are not shown.

#### Alerts and background work
- Notifications when a print finishes (with a camera photo), pauses, or Klipper reports an error.
- A persistent notification with the print status and progress.
- A home screen **widget** with the printer status.
- Background refresh about every 10 s while printing and about every 60 s otherwise.

#### Updates from GitHub
The app checks the releases of a given public repository: at startup (at most once every 12 hours) and on demand from menu ⋮ → Updates. After you choose "Update" it downloads the APK and opens the Android installer. Android always asks you to confirm the installation, and the first time you also need to allow the app to install from this source once.

The app comes preset with this repository (`xxsxx76/X4Remote`), so there is nothing to enter. You can change it in menu ⋮ → Updates → "Change repository" (format `username/name`).

### Installation
1. Download the `.apk` file from the latest release (the **Releases** section on the right side of this repository).
2. Open it on your phone and allow installation from this source when Android asks.
3. The app installs later versions itself (Updates in menu ⋮).

The source code is not published; this repository contains only the finished app.

### Requirements
- Android 8.0 (API 26) or newer.
- Printers running Klipper and Moonraker (web interface: Mainsail or Fluidd).
- For remote use: Tailscale installed and signed in on the phone, printers on the same Tailscale network.
- Moonraker must accept commands from the phone (`trusted_clients` in `moonraker.conf`).
- Light control and some other functions depend on macros in the printer configuration (e.g. `GANTRY_LIGHT_ON/OFF/SWITCH`).

### First start
1. Allow notifications.
2. Open **Printer list** and add your printers: name, local address (e.g. `http://192.168.1.20`) and Tailscale address (e.g. `http://100.x.y.z`).
3. Go back to the main screen and check that the status is **Connection: LOCAL**.
4. For more reliable alerts set the app's battery usage to "unrestricted".

### Good to know
- **EXIT** switches off monitoring and alerts and disconnects Tailscale. To keep receiving alerts, just minimise the app.
- Removing the app from the recent apps list also switches monitoring off.
- The layer number depends on data in the G-code file (slicer) and may not appear if it is missing.
- Remaining time is an estimate and may differ from Mainsail.
- Several live cameras over mobile data use a lot of traffic.
- Android or Tailscale may delay background actions.
- Connections to printers use `http://`. Do not expose printers to the internet; use Tailscale for remote access.
- There is no Android Auto version.
