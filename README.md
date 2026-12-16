# X4 Remote

**[Polski](#polski) · [English](#english)**

---

## Polski

Aplikacja na Androida do podglądu i obsługi drukarek 3D z Klipperem (Moonraker + Mainsail lub Fluidd), w domu i zdalnie przez Tailscale. Powstała do własnego użytku: każdy użytkownik ma na swoim telefonie własną listę drukarek.

**Wersja:** numer (`versionName`) widać obok nazwy na ekranie głównym i w menu ⋮ → Aktualizacje.

### Spis treści
- [Funkcje](#funkcje)
- [Makra i konfiguracja drukarki](#makra-i-konfiguracja-drukarki)
- [Instalacja](#instalacja) · [Wymagania](#wymagania) · [Pierwsze uruchomienie](#pierwsze-uruchomienie) · [Dobrze wiedzieć](#dobrze-wiedzieć)

### Funkcje

#### Ekran główny
Każda drukarka ma swoją kartę wybieraną zakładkami u góry (są też zakładki wszystkich drukarek i wszystkich kamer). Wszystko przełącza się przyciskami, bez przesuwania palcem. Aplikacja otwiera się na ostatnio wybranej zakładce. Drukarki online są na górze, offline pokazują tylko nazwę i status. Każda drukarka ma własny **kolor** (zakładka, pasek na karcie), który ustawiasz w Liście drukarek, dotykając lub przytrzymując kolorowe kółko. Karta zawiera:
- stan: drukuje, pauza, zakończony, anulowany, błąd Klippera, bezczynny, offline,
- **PAUZA / WZNÓW** i **STOP** (z potwierdzeniem) nad kamerą oraz mały czerwony przycisk **wyłączenia awaryjnego** (ośmiokąt z wykrzyknikiem, z potwierdzeniem),
- podgląd kamery na żywo (dotknięcie otwiera pełny ekran) z przyciskiem **Kamera**, który włącza i wyłącza podgląd osobno dla każdej drukarki,
- przycisk **Światło** (przełącza światło makrem `GANTRY_LIGHT_SWITCH`; gdy go nie ma, a są `GANTRY_LIGHT_ON/OFF`, pyta, czy włączyć czy wyłączyć) i przycisk **MAKRA**,
- w drugim rzędzie przycisk **MAKRA** i, podczas druku pliku z etykietami obiektów, **Pomiń obiekt** (patrz [Pomijanie obiektów](#pomijanie-obiektów)),
- nazwę pliku, procent i pasek postępu (jak „File position (relative)” w Mainsail),
- **numer warstwy** („Warstwa: 57/230”): z danych slicera, a gdy ich nie ma, wyliczony z metadanych pliku i aktualnej wysokości Z,
- pozostały czas i godzinę zakończenia („Pozostało: 2h 10min · koniec ok. 22:40”),
- miniaturę modelu (jeśli slicer zapisał ją w pliku G-code),
- temperatury dyszy i stołu,
- prędkość, przepływ i wentylator jako przyciski „− wartość +”: plus i minus zmieniają o 5%, dotknięcie wartości pozwala wpisać liczbę, a okrągła strzałka przy prędkości i przepływie przywraca 100%,
- żółtą linię z ostatnim komunikatem z makra (patrz [Komunikaty z makr](#komunikaty-z-makr-klippera)).

#### Dolny pasek
Cztery przyciski: **TEMP.**, **RUCH**, **FILAMENT**, **PLIKI**.

- **TEMP.** – tabela jak w Mainsail: dysza, stół, HOST i MCU (stan z mocą grzania, temperatura bieżąca i edytowalna docelowa), edytowalne szybkie nagrzewanie (presety z własnymi nazwami) i wykres temperatur. Pod spodem sekcja **Wentylatory**: każdy wykryty `fan_generic` ma przyciski „− wartość +” (co 5%), WYŁ. i wpisywanie wartości. Limity: dysza 300°C, stół 120°C.
- **RUCH** – okrągłe kółko sterowania osiami X/Y z przyciskiem HOME pośrodku, małe przyciski Z+/Z−, kamera z własnym przełącznikiem, a na dole korekta **Z offset**.
- **FILAMENT** – ładowanie i wyjmowanie filamentu: wybór kierunku, długości i prędkości oraz temperatury (pole z bieżącą wartością i przyciski materiałów z własnymi nazwami i temperaturami, edytowalne długim przytrzymaniem). Aplikacja nie pozwala ruszać zimną dyszą; minimalną temperaturę ruchu zmienisz, przytrzymując napis o dyszy na górze ekranu (obowiązuje wyższa wartość: z aplikacji albo `min_extrude_temp` z `printer.cfg`). Przycisk **Szybkie wycofanie** (parametry edytowalne długim przytrzymaniem) działa bez potwierdzenia, także podczas pauzy, ale nie w trakcie druku. Nad ustawianiem długości są przyciski **trybu druku** (patrz [Druk wielokolorowy](#druk-wielokolorowy)).
- **PLIKI** – pliki G-code z miniaturami modeli i historia wydruków z wyszukiwaniem oraz ponownym uruchomieniem wydruku.
- **MAKRA** (przycisk na karcie drukarki) – podgląd kamery z własnym przełącznikiem i przyciski wybranych makr Klippera. „Wybierz makra” otwiera listę z wyszukiwarką; wybór zapamiętuje się osobno dla każdej drukarki. Przełączniki pozwalają pokazać **makra**, **makra ukryte** (zaczynające się od `_`) i **polecenia Klippera**. Przed uruchomieniem aplikacja domyślnie pyta o potwierdzenie (można to wyłączyć w oknie wyboru, polecenia Klippera zawsze pytają).

#### Pomijanie obiektów
Podczas druku kilku obiektów naraz można pominąć jeden z nich (np. gdy się odkleił). Przycisk **Pomiń obiekt** na karcie drukarki pojawia się tylko wtedy, gdy plik ma etykiety obiektów. Ekran pokazuje rysunek stołu z ponumerowanymi zarysami obiektów (zielony: drukowany teraz, żółty: wybrany, szary z krzyżykiem: pominięty) oraz listę nazw z tymi samymi numerami. Dotknij obiektu na rysunku lub liście, żeby go zaznaczyć (lista sama się przewija), a czerwony przycisk **✕** przy nazwie pomija go po potwierdzeniu. Pominięcia nie da się cofnąć w trakcie wydruku. Wymaga sekcji `[exclude_object]` w `printer.cfg` i opcji „Label objects” w slicerze.

#### Druk wielokolorowy
Na karcie **FILAMENT**, nad ustawianiem długości, są dwa przyciski trybu: **JEDNOKOLOROWY** i **MULTIKOLOR** (aktywny jest podświetlony). Pojawiają się tylko przy drukarkach, które mają makra kolorów (patrz [Makra](#makra-i-konfiguracja-drukarki)).
- **MULTIKOLOR** otwiera okno: lista rozwijana „Ile kolorów?” (1–8) i po jednym polu „Kolor 1…n”. Dotknięcie pola otwiera paletę 16 kolorów (biały, czarny, szary, srebrny, czerwony, pomarańczowy, żółty, złoty, zielony, ciemny zielony, jasny niebieski, niebieski, fioletowy, różowy, brązowy, beżowy) oraz pole **Inny** z własną nazwą (nazwa jest tylko w aplikacji). **Zapisz** wysyła kolory do Klippera.
- **JEDNOKOLOROWY** po potwierdzeniu kasuje kolory wszystkich slotów.
- Kolor 1 odpowiada makru `T0`, kolor 2 makru `T1` i tak dalej. Kolory trzyma Klipper, więc te ustawione w konsoli też są widoczne w aplikacji.
- Podczas zmiany filamentu okno komunikatu pokazuje **kolorowy kwadrat z nazwą koloru** (np. „Zmiana koloru - filament 1 (czerwony)”), a pasek LED (jeśli jest) świeci tym kolorem.

#### Menu ⋮
Menu ma dwie grupy.

**Drukarka: nazwa** (dla drukarki, którą masz otwartą): Konsola (ostatnie polecenia jako przyciski; długie przytrzymanie usuwa je z listy), **Timelapse**, Panel WWW (Mainsail lub Fluidd, w aplikacji), **Przeglądy**, Restart Klippera, Restart firmware i **Wyłącz system** (zamyka system drukarki przed odłączeniem zasilania; ponowne włączenie wymaga chwilowego odłączenia zasilania). Restarty i wyłączenie ostrzegają, gdy trwa druk, i wymagają potwierdzenia.

**Aplikacja:** Tryb połączenia, Przeglądy (wszystkich drukarek), Lista drukarek, **Ustawienia**, Język / Language, Aktualizacje (z odnośnikiem do repozytorium) i Zamknij aplikację.

#### Ustawienia
Wspólne dla wszystkich drukarek, włączane suwakami (domyślnie wszystko włączone):
- **Powiadomienia:** okno z komunikatem makra w aplikacji, powiadomienie o komunikacie makra na telefonie, powiadomienia o stanie druku (koniec, pauza, błędy).
- **Wygląd:** **Ekran OLED**, czyli czarne tło oszczędzające baterię na ekranach OLED.

#### Timelapse
Menu ⋮ → Timelapse pokazuje nagrania z drukarki (data po lewej, rozmiar po prawej). Po wybraniu pliku odtwarza się on w oknie podglądu, które można zatrzymać i przewijać; jest też **Pełny ekran**. Przyciski: **Pobierz** (zapis do telefonu, w folderze Movies/X4Remote) i **Usuń z drukarki** (z potwierdzeniem). Wymaga komponentu Moonraker-Timelapse (katalog `timelapse` w Moonraker).

#### Przeglądy
Przypomnienia o konserwacji osobno dla każdej drukarki (menu ⋮ → Przeglądy). Zadania liczą się w godzinach druku albo dniach od ostatniego przeglądu, według danych z historii Moonrakera (`/server/history/totals`). Jest kilka gotowych zadań, które można zmienić, a także własne: dodawanie, zmiana nazwy i progów, **Ukryj** i **Przywróć ukryte** oraz **Usuń** na stałe po potwierdzeniu. Po przekroczeniu progu aplikacja wysyła powiadomienie (sprawdza co ok. 30 minut). Monity można w całości wyłączyć w oknie Przeglądów.

#### Język
Aplikacja jest po polsku i po angielsku. Domyślnie używa języka telefonu, a w menu ⋮ → „Język / Language” można wybrać go ręcznie. Teksty komunikatów z drukarki i Klippera pozostają w oryginale.

#### Połączenie
| Tryb | Działanie |
|---|---|
| AUTO | Lokalnie, gdy choć jedna drukarka odpowiada. Bez dostępu do sieci drukarek włącza Tailscale, a po powrocie rozłącza VPN, który sam włączył. |
| LOKALNIE | Tylko adresy lokalne. Rozłącza VPN. |
| ZDALNIE | Tylko przez Tailscale, także w domu. |

Tryb ręczny wraca do AUTO po wyjściu lub nowym uruchomieniu aplikacji.

#### Komunikaty z makr Klippera
Tekst zaczynający się od `APP:` pojawia się w aplikacji jako żółta linia komunikatu, okno i powiadomienie, bez znacznika. Komunikat można zamknąć ✕ i wygasa sam po 15 minutach. Przycisk **OK** zamyka okno, a **WZNÓW** (przy pauzie) po potwierdzeniu wznawia wydruk. Jeśli wznowisz druk przyciskiem na drukarce, okno zamyka się samo. Okno i powiadomienia można wyłączyć w Ustawieniach. Komunikaty wysłane, zanim aplikacja zaczęła nasłuchiwać drukarki, nie są pokazywane.

Jeśli w komunikacie jest zapis „filament N” (N od 1 do 8), aplikacja dopisuje nazwę koloru slotu i pokazuje kolorowy kwadrat.

#### Alerty i praca w tle
- Powiadomienia o zakończeniu wydruku (ze zdjęciem z kamery), pauzie i błędzie drukarki lub Klippera (można je wyłączyć w Ustawieniach).
- Stałe powiadomienie ze statusem i postępem wydruku.
- **Widżet** na ekranie głównym telefonu ze statusem drukarki.
- Odświeżanie w tle co około 10 s podczas druku i co około 60 s w pozostałym czasie.

#### Aktualizacje z GitHuba
Aplikacja sprawdza wydania (Releases) wskazanego publicznego repozytorium: przy starcie (najwyżej raz na 12 godzin) i na żądanie z menu ⋮ → Aktualizacje. Po wybraniu „Aktualizuj” pobiera APK i otwiera instalator Androida. Android zawsze prosi o potwierdzenie instalacji, a przy pierwszej aktualizacji trzeba też raz zezwolić aplikacji na instalowanie z tego źródła. Aplikacja ma domyślnie ustawione to repozytorium (`xxsxx76/X4Remote`), a w oknie Aktualizacje jest ono odnośnikiem do strony. Można je zmienić przyciskiem „Zmień repozytorium” (format `login/nazwa`).

### Makra i konfiguracja drukarki

Większość funkcji działa od razu, bez żadnych makr. Makra są potrzebne tylko do trzech rzeczy: **światła**, **komunikatów o zmianie filamentu** i **kolorów filamentów**. Poniżej wszystko, co trzeba dodać.

| Funkcja | Czego wymaga | Obowiązkowe? |
|---|---|---|
| Podgląd, sterowanie, temperatury, wentylatory, pliki | Klipper + Moonraker, `trusted_clients` dla telefonu | tak |
| Wentylatory w TEMP. | sekcje `[fan_generic nazwa]` w `printer.cfg` | tylko dla tych wentylatorów |
| Przyciski wybranych makr | dowolne makra Klippera | nie |
| Światło | makra `GANTRY_LIGHT_SWITCH` (albo `GANTRY_LIGHT_ON` i `GANTRY_LIGHT_OFF`) | nie |
| Komunikaty i okno zmiany filamentu | makra `T0`–`T7` z linią `APP:` | nie |
| Kolory filamentów (JEDNOKOLOROWY / MULTIKOLOR) | plik `filament_colors.cfg` | nie |
| Pasek LED z kolorem filamentu | `neopixel.cfg` (pasek WS2812) | nie |
| Przeglądy | Moonraker z historią (`[history]`, domyślnie w Mainsail i Fluidd) | nie |
| Timelapse | komponent Moonraker-Timelapse | nie |

**Ważne:** Klipper traktuje znak `#` jako początek komentarza w dowolnym miejscu linii, także wewnątrz makra. Nie używaj go w kodzie makr (komentarze zaczynaj od `#` na początku linii).

#### 1. Moonraker
W `moonraker.conf` telefon musi być na liście zaufanych klientów, np.:

```
[authorization]
trusted_clients:
    192.168.1.0/24
    100.64.0.0/10
cors_domains:
    *
```

`100.64.0.0/10` to adresy Tailscale. Dopasuj zakresy do swojej sieci.

#### 2. Światło
Wystarczy makro `GANTRY_LIGHT_SWITCH`, które przełącza światło. Przykład dla pinu wyjściowego (`[output_pin light]` w `printer.cfg`):

```
[gcode_macro GANTRY_LIGHT_SWITCH]
gcode:
    {% if printer["output_pin light"].value > 0 %}
        SET_PIN PIN=light VALUE=0
    {% else %}
        SET_PIN PIN=light VALUE=1
    {% endif %}
```

Jeśli masz osobne `GANTRY_LIGHT_ON` i `GANTRY_LIGHT_OFF`, aplikacja zapyta, którego użyć.

#### 3. Zmiana filamentu (T0–T7)
Makro wysyła komunikat z `APP:`, piszczy tyle razy, którym filamentem jest (T0 raz, T1 dwa razy…) i wstrzymuje druk. Wywołanie `LED_FILAMENT` jest potrzebne tylko przy pasku LED; warunek sprawia, że to samo makro działa też bez niego:

```
[gcode_macro T0]
gcode:
    {action_respond_info("APP: Zmiana koloru - filament 1")}
    {% if 'gcode_macro LED_FILAMENT' in printer %}
        LED_FILAMENT T=0
    {% endif %}
    {% for i in range(1) %}
        M300 S1200 P200
        {% if i < 0 %} G4 P120 {% endif %}
    {% endfor %}
    PAUSE
```

Dla `T1`…`T7` zmień numer w komunikacie (`filament 2` itd.), w `LED_FILAMENT T=…`, liczbę w `range(…)` (2, 3, … 8) oraz warunek `i < n-1`. Aplikacja rozpoznaje numer po zapisie „filament N”, więc zostaw go w tekście komunikatu.

#### 4. Kolory filamentów
Zapisz poniższy plik jako `filament_colors.cfg` obok `printer.cfg` i dołącz go linią `[include filament_colors.cfg]`. Działa na każdej drukarce, także bez paska LED. Gdy Klipper zobaczy makro `SET_FILAMENT_COLORS`, aplikacja pokaże przyciski JEDNOKOLOROWY / MULTIKOLOR. Kolory nie są zapamiętywane po restarcie Klippera.

<details>
<summary>filament_colors.cfg</summary>

```
# =====================================================================
#  filament_colors.cfg - kolory filamentow T0-T8
#
#  Dziala na kazdej drukarce, takze bez paska LED. Aplikacja X4 Remote
#  pokazuje przyciski JEDNOKOLOROWY / MULTIKOLOR, gdy drukarka ma makro
#  SET_FILAMENT_COLORS.
#
#  Dolacz w printer.cfg:
#      [include filament_colors.cfg]
#
#  Jesli drukarka ma tez pasek LED (neopixel.cfg), dolacz oba pliki.
#  Po ustawieniu koloru w konsoli pasek pokaze podglad na 5 s
#  (tylko gdy makro LED_FILAMENT istnieje).
# =====================================================================

# ---------------------------------------------------------------------
#  KOLORY FILAMENTOW (T0 - T8)
#
#  Aplikacja wysyla same kody hex, np.:
#    SET_FILAMENT_COLORS C0=ff0000 C1=0000ff C2=ffffff
#  Pojedynczo, recznie (hex albo nazwa):
#    SET_FILAMENT_COLOR T=0 COLOR=ff0000
#    SET_FILAMENT_COLOR T=1 COLOR=niebieski
#  Nazwy (bez polskich znakow): bialy/white, czarny/black, szary/gray,
#    srebrny/silver, czerwony/red, pomaranczowy/orange, zolty/yellow,
#    zloty/gold, zielony/green, ciemnozielony/darkgreen,
#    jasnoniebieski/lightblue, niebieski/blue, fioletowy/purple,
#    rozowy/pink, brazowy/brown, bezowy/beige
#  COLOR=inny (albo other) kasuje kolor slotu.
#
#  Zmiana filamentu: w makrze T0-T8 dopisz przed PAUSE  LED_FILAMENT T=0
#  (T1 -> T=1 ...). Diody 9-11 pokazuja wtedy wzor koloru, az do
#  wznowienia druku. Diody 7 i 8 migaja rownolegle na zolto (pauza).
#  Podglad na 5 s (gdy nic sie nie drukuje):  LED_FILAMENT T=1 TEST=1
#
#  Wzory na trzech diodach (rozpoznawane po kodzie koloru):
#    000000 czarny   - slaby bialy, miga (3 diody)
#    808080 szary    - slaby bialy, stale (3 diody)
#    c0c0c0 srebrny  - bialy, niebieski, bialy (miga)
#    f5deb3 bezowy   - bialy, cieply zolty, bialy (miga)
#    brak koloru     - czerwony, zielony, niebieski (miga) = "Inny"
#    pozostale       - jeden kolor na wszystkich trzech (miga)
#  Kolory nie sa zapamietywane po restarcie Klippera.
# ---------------------------------------------------------------------
[gcode_macro _FIL_COLORS]
# kod hex koloru; pusty = nieprzypisany ("Inny")
variable_t0: ""
variable_t1: ""
variable_t2: ""
variable_t3: ""
variable_t4: ""
variable_t5: ""
variable_t6: ""
variable_t7: ""
variable_t8: ""
gcode:

[gcode_macro SET_FILAMENT_COLOR]
description: Kolor filamentu, np. SET_FILAMENT_COLOR T=0 COLOR=ff0000 (hex lub nazwa)
gcode:
  {% set t = params.T|default(-1)|int %}
  {% set raw = params.COLOR|default('')|string|lower|replace(' ', '')|replace('_', '')|replace('-', '') %}
  {% set names = {'bialy': 'ffffff', 'white': 'ffffff', 'czarny': '000000', 'black': '000000', 'szary': '808080', 'gray': '808080', 'grey': '808080', 'srebrny': 'c0c0c0', 'silver': 'c0c0c0', 'czerwony': 'ff0000', 'red': 'ff0000', 'pomaranczowy': 'ff6000', 'orange': 'ff6000', 'zolty': 'ffff00', 'yellow': 'ffff00', 'zloty': 'ffc000', 'gold': 'ffc000', 'zielony': '00ff00', 'green': '00ff00', 'ciemnozielony': '008000', 'ciemnyzielony': '008000', 'darkgreen': '008000', 'jasnoniebieski': '00c0ff', 'jasnyniebieski': '00c0ff', 'lightblue': '00c0ff', 'niebieski': '0000ff', 'blue': '0000ff', 'fioletowy': '8000ff', 'purple': '8000ff', 'rozowy': 'ff50a0', 'pink': 'ff50a0', 'brazowy': '804000', 'brown': '804000', 'bezowy': 'f5deb3', 'beige': 'f5deb3'} %}
  {% set clear = raw in ['inny', 'other', 'none', 'brak'] %}
  {% set hx = names[raw] if raw in names else raw %}
  {% set valid = clear or (hx|length == 6 and hx[0:2]|int(-1, 16) >= 0 and hx[2:4]|int(-1, 16) >= 0 and hx[4:6]|int(-1, 16) >= 0) %}
  {% if t < 0 or t > 8 %}
    RESPOND TYPE=error MSG="SET_FILAMENT_COLOR: podaj T od 0 do 8, np. T=0"
  {% elif not valid %}
    RESPOND TYPE=error MSG="SET_FILAMENT_COLOR: zly kolor '{raw}' - podaj hex (np. ff0000) albo nazwe (np. red, czerwony)"
  {% else %}
    {% set store = '' if clear else hx %}
    SET_GCODE_VARIABLE MACRO=_FIL_COLORS VARIABLE=t{t} VALUE='"{store}"'
    {% if params.QUIET|default(0)|int == 0 %}
      RESPOND MSG="Filament T{t}: kolor {store|upper if store else 'inny (brak)'}"
      {% if 'gcode_macro LED_FILAMENT' in printer %}
        LED_FILAMENT T={t} TEST=1
      {% endif %}
    {% endif %}
  {% endif %}

[gcode_macro SET_FILAMENT_COLORS]
description: Wiele kolorow naraz, np. SET_FILAMENT_COLORS C0=ff0000 C1=0000ff C2=ffffff
gcode:
  {% for i in range(9) %}
    {% if ('C' ~ i) in params %}
      SET_FILAMENT_COLOR T={i} COLOR={params['C' ~ i]} QUIET=1
    {% endif %}
  {% endfor %}
  RESPOND MSG="Kolory filamentow ustawione"
```

</details>

Ręcznie w konsoli: `SET_FILAMENT_COLOR T=0 COLOR=ff0000` albo `COLOR=czerwony`; kilka naraz: `SET_FILAMENT_COLORS C0=ff0000 C1=0000ff`; `COLOR=inny` kasuje kolor slotu.

#### 5. Pasek LED (opcjonalnie)
Aplikacja nie wymaga paska. Jeśli go masz (WS2812 / Neopixel), osobny plik `neopixel.cfg` pokazuje na nim postęp druku, pauzę, błędy i temperatury, a przy zmianie filamentu diody 9–11 migają kolorem filamentu z makra `LED_FILAMENT`. Dołącz oba pliki:

```
[include filament_colors.cfg]
[include neopixel.cfg]
```

Przykładowy `neopixel.cfg` (25 diod, pin `PA3`) jest dostępny na prośbę; dostosuj pin, liczbę diod i kolejność kolorów do swojego paska.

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
- Światło, komunikaty i kolory filamentów zależą od makr opisanych wyżej.

### Pierwsze uruchomienie
1. Zezwól na powiadomienia.
2. Otwórz **Lista drukarek** i dodaj drukarki: nazwa, adres lokalny (np. `http://192.168.1.20`) i adres Tailscale (np. `http://100.x.y.z`).
3. Wróć na ekran główny i sprawdź, czy status to **Połączenie: LOKALNE**.
4. Dla pewniejszych alertów ustaw dla aplikacji baterię na „bez ograniczeń”.

### Dobrze wiedzieć
- **Zamknij aplikację** wyłącza monitoring i alerty oraz rozłącza Tailscale. Aby dostawać alerty, tylko zminimalizuj aplikację.
- Usunięcie aplikacji z listy ostatnich także wyłącza monitoring.
- Numer warstwy zależy od danych w pliku G-code (slicer) i może się nie pokazać, jeśli ich nie ma.
- Pozostały czas to przybliżenie i może różnić się od Mainsail.
- Kilka kamer na żywo przez dane komórkowe zużywa dużo transferu.
- Android lub Tailscale mogą opóźniać działania w tle.
- Połączenia z drukarkami używają `http://`. Nie wystawiaj drukarek do internetu; zdalnie korzystaj z Tailscale.
- Aplikacja nie ma wersji na Android Auto.

---

## English

Android app for monitoring and controlling 3D printers running Klipper (Moonraker + Mainsail or Fluidd), at home and remotely over Tailscale. It was built for personal use: every user keeps their own printer list on their phone.

**Version:** the version number is shown next to the app name on the main screen and in menu ⋮ → Updates.

### Contents
- [Features](#features)
- [Macros and printer configuration](#macros-and-printer-configuration)
- [Installation](#installation) · [Requirements](#requirements) · [First start](#first-start) · [Good to know](#good-to-know)

### Features

#### Main screen
Each printer has its own card, selected with the tabs at the top (there are also tabs for all printers and for all cameras). Everything is switched with buttons; there is no swiping between screens. The app opens on the last selected tab. Online printers are listed first, offline ones show only their name and status. Each printer has its own **color** (tab, bar on the card), which you set in the Printer list by tapping or long-pressing the colored dot. A card contains:
- state: printing, paused, complete, cancelled, Klipper error, idle, offline,
- **PAUSE / RESUME** and **STOP** (with confirmation) above the camera, plus a small red **emergency stop** button (an octagon with an exclamation mark, with confirmation),
- a live camera view (tap to open full screen) with a **Camera** button that switches the preview on and off for each printer separately,
- a **Light** button (toggles the light with the `GANTRY_LIGHT_SWITCH` macro; if it is missing but `GANTRY_LIGHT_ON/OFF` exist, it asks whether to turn it on or off) and a **MACROS** button,
- in the second row a **MACROS** button and, while printing a file with object labels, **Skip object** (see [Skipping objects](#skipping-objects)),
- file name, percentage and a progress bar (like "File position (relative)" in Mainsail),
- the **layer number** ("Layer: 57/230"): taken from the slicer data, or, when it is missing, calculated from the file metadata and the current Z height,
- the remaining time and the finish time ("Remaining: 2h 10min · ends ~22:40"),
- a thumbnail of the model (if the slicer stored one in the G-code file),
- nozzle and bed temperatures,
- speed, flow and fan as "− value +" buttons: plus and minus change the value by 5%, tapping the value lets you type a number, and the round arrow next to speed and flow resets them to 100%,
- a yellow line with the latest macro message (see [Messages from Klipper macros](#messages-from-klipper-macros)).

#### Bottom bar
Four buttons: **TEMP.**, **MOTION**, **FILAMENT**, **FILES**.

- **TEMP.** – a table like in Mainsail: nozzle, bed, HOST and MCU (state with heating power, current temperature and editable target), editable quick-heat presets (with your own names) and a temperature chart. Below it a **Fans** section: every detected `fan_generic` has "− value +" buttons (5% steps), OFF and typing a value. Limits: nozzle 300°C, bed 120°C.
- **MOTION** – a round control wheel for the X/Y axes with a HOME button in the middle, small Z+/Z− buttons, a camera with its own switch and the **Z offset** adjustment at the bottom.
- **FILAMENT** – loading and unloading filament: choose direction, length, speed and temperature (a field with the current value and material buttons with your own names and temperatures, editable with a long press). The app does not let you move filament with a cold nozzle; you can change the minimum movement temperature by long-pressing the nozzle text at the top of the screen (the higher of the app value and `min_extrude_temp` from `printer.cfg` applies). The **Quick retract** button (parameters editable with a long press) works without confirmation, also while paused, but not while printing. Above the length setting there are the **print mode** buttons (see [Multicolor printing](#multicolor-printing)).
- **FILES** – G-code files with model thumbnails and print history with search and the ability to start a print again.
- **MACROS** (button on the printer card) – a camera preview with its own switch and buttons for the Klipper macros you choose. "Choose macros" opens a list with search; the selection is remembered per printer. Switches let you show **macros**, **hidden macros** (starting with `_`) and **Klipper commands**. By default the app asks for confirmation before running one (this can be switched off in the selection window; Klipper commands always ask).

#### Skipping objects
When printing several objects at once you can skip one (e.g. when it came loose). The **Skip object** button on the printer card appears only when the file has object labels. The screen shows a drawing of the bed with numbered object outlines (green: printing now, yellow: selected, gray with a cross: skipped) and a list of names with the same numbers. Tap an object on the drawing or in the list to select it (the list scrolls by itself), and the red **✕** button next to its name skips it after confirmation. A skip cannot be undone during the print. Requires an `[exclude_object]` section in `printer.cfg` and "Label objects" enabled in the slicer.

#### Multicolor printing
On the **FILAMENT** card, above the length setting, there are two mode buttons: **SINGLE COLOR** and **MULTICOLOR** (the active one is highlighted). They appear only on printers that have the color macros (see [Macros](#macros-and-printer-configuration)).
- **MULTICOLOR** opens a window: a "How many colors?" drop-down (1–8) and one "Color 1…n" field per color. Tapping a field opens a palette of 16 colors (white, black, gray, silver, red, orange, yellow, gold, green, dark green, light blue, blue, purple, pink, brown, beige) and an **Other** field with your own name (the name is kept only in the app). **Save** sends the colors to Klipper.
- **SINGLE COLOR** clears the colors of all slots after confirmation.
- Color 1 corresponds to the `T0` macro, color 2 to `T1` and so on. Klipper holds the colors, so ones set in the console also show in the app.
- During a filament change the message window shows a **colored square with the color name** (e.g. "Color change - filament 1 (red)"), and the LED strip (if you have one) lights up in that color.

#### Menu ⋮
The menu has two groups.

**Printer: name** (for the printer you have open): Console (recent commands as buttons; a long press removes one from the list), **Timelapse**, Web interface (Mainsail or Fluidd, inside the app), **Maintenance**, Restart Klipper, Restart firmware and **Shut down system** (shuts down the printer's host before you cut the power; turning it on again needs a short power disconnect). Restarts and shutdown warn you when a print is running and ask for confirmation.

**Application:** Connection mode, Maintenance (all printers), Printer list, **Settings**, Language, Updates (with a link to the repository) and Close the app.

#### Settings
Shared by all printers, switched with toggles (everything is on by default):
- **Notifications:** the macro message window in the app, the macro message notification on the phone, print status notifications (finished, paused, errors).
- **Appearance:** **OLED screen**, a black background that saves battery on OLED screens.

#### Timelapse
Menu ⋮ → Timelapse lists the recordings on the printer (date on the left, size on the right). A selected file plays in a preview window that you can pause and scrub; there is also **Full screen**. Buttons: **Download** (saves to the phone, in Movies/X4Remote) and **Delete from printer** (with confirmation). Requires the Moonraker-Timelapse component (the `timelapse` directory in Moonraker).

#### Maintenance
Maintenance reminders for each printer separately (menu ⋮ → Maintenance). Tasks count in print hours or days since the last service, from Moonraker's history (`/server/history/totals`). There are several ready-made tasks you can change, plus your own: adding, renaming and changing thresholds, **Hide** and **Restore hidden**, and **Delete** permanently after confirmation. When a threshold is exceeded the app sends a notification (it checks about every 30 minutes). Reminders can be switched off completely in the Maintenance window.

#### Language
The app is available in Polish and English. By default it uses the phone language, and you can choose the language manually in menu ⋮ → "Język / Language". Messages coming from the printer and Klipper stay in their original language.

#### Connection
| Mode | Behaviour |
|---|---|
| AUTO | Local when at least one printer answers. Without access to the printers' network it turns Tailscale on, and when you return it disconnects the VPN it started itself. |
| LOCAL | Local addresses only. Disconnects the VPN. |
| REMOTE | Tailscale only, also at home. |

A manual mode returns to AUTO after exiting or restarting the app.

#### Messages from Klipper macros
Text starting with `APP:` appears in the app as a yellow message line, a dialog and a notification, without the prefix. The message can be dismissed with ✕ and expires on its own after 15 minutes. **OK** closes the dialog, and **RESUME** (while paused) resumes the print after confirmation. If you resume the print with the button on the printer, the dialog closes by itself. The dialog and notifications can be switched off in Settings. Messages sent before the app started listening to the printer are not shown.

If the message contains "filament N" (N from 1 to 8), the app adds the slot's color name and shows a colored square.

#### Alerts and background work
- Notifications when a print finishes (with a camera photo), pauses, or the printer or Klipper reports an error (can be switched off in Settings).
- A persistent notification with the print status and progress.
- A home screen **widget** with the printer status.
- Background refresh about every 10 s while printing and about every 60 s otherwise.

#### Updates from GitHub
The app checks the releases of a given public repository: at startup (at most once every 12 hours) and on demand from menu ⋮ → Updates. After you choose "Update" it downloads the APK and opens the Android installer. Android always asks you to confirm the installation, and the first time you also need to allow the app to install from this source once. The app comes preset with this repository (`xxsxx76/X4Remote`), and in the Updates window it is a link to the page. You can change it with "Change repository" (format `username/name`).

### Macros and printer configuration

Most features work right away, without any macros. Macros are needed for just three things: the **light**, **filament change messages** and **filament colors**. Below is everything you need to add.

| Feature | Requires | Mandatory? |
|---|---|---|
| Monitoring, control, temperatures, fans, files | Klipper + Moonraker, `trusted_clients` for the phone | yes |
| Fans in TEMP. | `[fan_generic name]` sections in `printer.cfg` | only for those fans |
| Buttons for chosen macros | any Klipper macros | no |
| Light | `GANTRY_LIGHT_SWITCH` macro (or `GANTRY_LIGHT_ON` and `GANTRY_LIGHT_OFF`) | no |
| Filament change messages and window | `T0`–`T7` macros with an `APP:` line | no |
| Filament colors (SINGLE COLOR / MULTICOLOR) | the `filament_colors.cfg` file | no |
| LED strip showing the filament color | `neopixel.cfg` (WS2812 strip) | no |
| Maintenance | Moonraker with history (`[history]`, on by default in Mainsail and Fluidd) | no |
| Timelapse | the Moonraker-Timelapse component | no |

**Important:** Klipper treats the `#` character as the start of a comment anywhere in a line, also inside a macro. Do not use it in macro code (start comments with `#` at the beginning of a line).

#### 1. Moonraker
In `moonraker.conf` the phone must be on the list of trusted clients, e.g.:

```
[authorization]
trusted_clients:
    192.168.1.0/24
    100.64.0.0/10
cors_domains:
    *
```

`100.64.0.0/10` is the Tailscale address range. Adjust the ranges to your network.

#### 2. Light
A single `GANTRY_LIGHT_SWITCH` macro that toggles the light is enough. Example for an output pin (`[output_pin light]` in `printer.cfg`):

```
[gcode_macro GANTRY_LIGHT_SWITCH]
gcode:
    {% if printer["output_pin light"].value > 0 %}
        SET_PIN PIN=light VALUE=0
    {% else %}
        SET_PIN PIN=light VALUE=1
    {% endif %}
```

If you have separate `GANTRY_LIGHT_ON` and `GANTRY_LIGHT_OFF`, the app asks which one to use.

#### 3. Filament change (T0–T7)
The macro sends an `APP:` message, beeps as many times as the filament number (T0 once, T1 twice…) and pauses the print. The `LED_FILAMENT` call is needed only with an LED strip; the condition lets the same macro work without it:

```
[gcode_macro T0]
gcode:
    {action_respond_info("APP: Color change - filament 1")}
    {% if 'gcode_macro LED_FILAMENT' in printer %}
        LED_FILAMENT T=0
    {% endif %}
    {% for i in range(1) %}
        M300 S1200 P200
        {% if i < 0 %} G4 P120 {% endif %}
    {% endfor %}
    PAUSE
```

For `T1`…`T7` change the number in the message (`filament 2`, etc.), in `LED_FILAMENT T=…`, the number in `range(…)` (2, 3, … 8) and the condition `i < n-1`. The app recognises the number from "filament N", so keep it in the message text.

#### 4. Filament colors
Save the file below as `filament_colors.cfg` next to `printer.cfg` and include it with the line `[include filament_colors.cfg]`. It works on any printer, also without an LED strip. When Klipper sees the `SET_FILAMENT_COLORS` macro, the app shows the SINGLE COLOR / MULTICOLOR buttons. The colors are not kept after a Klipper restart.

<details>
<summary>filament_colors.cfg</summary>

```
# =====================================================================
#  filament_colors.cfg - kolory filamentow T0-T8
#
#  Dziala na kazdej drukarce, takze bez paska LED. Aplikacja X4 Remote
#  pokazuje przyciski JEDNOKOLOROWY / MULTIKOLOR, gdy drukarka ma makro
#  SET_FILAMENT_COLORS.
#
#  Dolacz w printer.cfg:
#      [include filament_colors.cfg]
#
#  Jesli drukarka ma tez pasek LED (neopixel.cfg), dolacz oba pliki.
#  Po ustawieniu koloru w konsoli pasek pokaze podglad na 5 s
#  (tylko gdy makro LED_FILAMENT istnieje).
# =====================================================================

# ---------------------------------------------------------------------
#  KOLORY FILAMENTOW (T0 - T8)
#
#  Aplikacja wysyla same kody hex, np.:
#    SET_FILAMENT_COLORS C0=ff0000 C1=0000ff C2=ffffff
#  Pojedynczo, recznie (hex albo nazwa):
#    SET_FILAMENT_COLOR T=0 COLOR=ff0000
#    SET_FILAMENT_COLOR T=1 COLOR=niebieski
#  Nazwy (bez polskich znakow): bialy/white, czarny/black, szary/gray,
#    srebrny/silver, czerwony/red, pomaranczowy/orange, zolty/yellow,
#    zloty/gold, zielony/green, ciemnozielony/darkgreen,
#    jasnoniebieski/lightblue, niebieski/blue, fioletowy/purple,
#    rozowy/pink, brazowy/brown, bezowy/beige
#  COLOR=inny (albo other) kasuje kolor slotu.
#
#  Zmiana filamentu: w makrze T0-T8 dopisz przed PAUSE  LED_FILAMENT T=0
#  (T1 -> T=1 ...). Diody 9-11 pokazuja wtedy wzor koloru, az do
#  wznowienia druku. Diody 7 i 8 migaja rownolegle na zolto (pauza).
#  Podglad na 5 s (gdy nic sie nie drukuje):  LED_FILAMENT T=1 TEST=1
#
#  Wzory na trzech diodach (rozpoznawane po kodzie koloru):
#    000000 czarny   - slaby bialy, miga (3 diody)
#    808080 szary    - slaby bialy, stale (3 diody)
#    c0c0c0 srebrny  - bialy, niebieski, bialy (miga)
#    f5deb3 bezowy   - bialy, cieply zolty, bialy (miga)
#    brak koloru     - czerwony, zielony, niebieski (miga) = "Inny"
#    pozostale       - jeden kolor na wszystkich trzech (miga)
#  Kolory nie sa zapamietywane po restarcie Klippera.
# ---------------------------------------------------------------------
[gcode_macro _FIL_COLORS]
# kod hex koloru; pusty = nieprzypisany ("Inny")
variable_t0: ""
variable_t1: ""
variable_t2: ""
variable_t3: ""
variable_t4: ""
variable_t5: ""
variable_t6: ""
variable_t7: ""
variable_t8: ""
gcode:

[gcode_macro SET_FILAMENT_COLOR]
description: Kolor filamentu, np. SET_FILAMENT_COLOR T=0 COLOR=ff0000 (hex lub nazwa)
gcode:
  {% set t = params.T|default(-1)|int %}
  {% set raw = params.COLOR|default('')|string|lower|replace(' ', '')|replace('_', '')|replace('-', '') %}
  {% set names = {'bialy': 'ffffff', 'white': 'ffffff', 'czarny': '000000', 'black': '000000', 'szary': '808080', 'gray': '808080', 'grey': '808080', 'srebrny': 'c0c0c0', 'silver': 'c0c0c0', 'czerwony': 'ff0000', 'red': 'ff0000', 'pomaranczowy': 'ff6000', 'orange': 'ff6000', 'zolty': 'ffff00', 'yellow': 'ffff00', 'zloty': 'ffc000', 'gold': 'ffc000', 'zielony': '00ff00', 'green': '00ff00', 'ciemnozielony': '008000', 'ciemnyzielony': '008000', 'darkgreen': '008000', 'jasnoniebieski': '00c0ff', 'jasnyniebieski': '00c0ff', 'lightblue': '00c0ff', 'niebieski': '0000ff', 'blue': '0000ff', 'fioletowy': '8000ff', 'purple': '8000ff', 'rozowy': 'ff50a0', 'pink': 'ff50a0', 'brazowy': '804000', 'brown': '804000', 'bezowy': 'f5deb3', 'beige': 'f5deb3'} %}
  {% set clear = raw in ['inny', 'other', 'none', 'brak'] %}
  {% set hx = names[raw] if raw in names else raw %}
  {% set valid = clear or (hx|length == 6 and hx[0:2]|int(-1, 16) >= 0 and hx[2:4]|int(-1, 16) >= 0 and hx[4:6]|int(-1, 16) >= 0) %}
  {% if t < 0 or t > 8 %}
    RESPOND TYPE=error MSG="SET_FILAMENT_COLOR: podaj T od 0 do 8, np. T=0"
  {% elif not valid %}
    RESPOND TYPE=error MSG="SET_FILAMENT_COLOR: zly kolor '{raw}' - podaj hex (np. ff0000) albo nazwe (np. red, czerwony)"
  {% else %}
    {% set store = '' if clear else hx %}
    SET_GCODE_VARIABLE MACRO=_FIL_COLORS VARIABLE=t{t} VALUE='"{store}"'
    {% if params.QUIET|default(0)|int == 0 %}
      RESPOND MSG="Filament T{t}: kolor {store|upper if store else 'inny (brak)'}"
      {% if 'gcode_macro LED_FILAMENT' in printer %}
        LED_FILAMENT T={t} TEST=1
      {% endif %}
    {% endif %}
  {% endif %}

[gcode_macro SET_FILAMENT_COLORS]
description: Wiele kolorow naraz, np. SET_FILAMENT_COLORS C0=ff0000 C1=0000ff C2=ffffff
gcode:
  {% for i in range(9) %}
    {% if ('C' ~ i) in params %}
      SET_FILAMENT_COLOR T={i} COLOR={params['C' ~ i]} QUIET=1
    {% endif %}
  {% endfor %}
  RESPOND MSG="Kolory filamentow ustawione"
```

</details>

By hand in the console: `SET_FILAMENT_COLOR T=0 COLOR=ff0000` or `COLOR=red`; several at once: `SET_FILAMENT_COLORS C0=ff0000 C1=0000ff`; `COLOR=other` clears a slot's color.

#### 5. LED strip (optional)
The app does not require a strip. If you have one (WS2812 / Neopixel), a separate `neopixel.cfg` file shows print progress, pause, errors and temperatures on it, and during a filament change LEDs 9–11 blink in the filament color from the `LED_FILAMENT` macro. Include both files:

```
[include filament_colors.cfg]
[include neopixel.cfg]
```

An example `neopixel.cfg` (25 LEDs, pin `PA3`) is available on request; adjust the pin, LED count and color order to your strip.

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
- The light, messages and filament colors depend on the macros described above.

### First start
1. Allow notifications.
2. Open **Printer list** and add your printers: name, local address (e.g. `http://192.168.1.20`) and Tailscale address (e.g. `http://100.x.y.z`).
3. Go back to the main screen and check that the status is **Connection: LOCAL**.
4. For more reliable alerts set the app's battery usage to "unrestricted".

### Good to know
- **Close the app** switches off monitoring and alerts and disconnects Tailscale. To keep receiving alerts, just minimise the app.
- Removing the app from the recent apps list also switches monitoring off.
- The layer number depends on data in the G-code file (slicer) and may not appear if it is missing.
- Remaining time is an estimate and may differ from Mainsail.
- Several live cameras over mobile data use a lot of traffic.
- Android or Tailscale may delay background actions.
- Connections to printers use `http://`. Do not expose printers to the internet; use Tailscale for remote access.
- There is no Android Auto version.
