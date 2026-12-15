# PulpitOS

**Symulacja środowiska pulpitu w przeglądarce — jeden plik HTML, zero backendu.**

PulpitOS odtwarza w oknie przeglądarki pulpit, okna, pasek zadań, menu Start, eksplorator
plików, konsolę ze skryptami `.bat`, odtwarzacze multimediów, przeglądarkę systemową
oraz sklep z aplikacjami. Całość działa po stronie klienta — nie ma serwera
aplikacyjnego ani bazy danych.

| | |
|---|---|
| **Demo** | https://wilczur7.github.io/pulpitos/ |
| **Repozytorium** | https://github.com/wilczur7/pulpitos |
| **Autor** | Paweł Wilczewski · wilczewski.pw@gmail.com |
| **Licencja** | nieodpłatna, osobista, niekomercyjna |

---

## Spis treści

1. [Czym jest, a czym nie jest](#1-czym-jest-a-czym-nie-jest)
2. [Uruchomienie](#2-uruchomienie)
3. [Możliwości](#3-możliwości)
4. [Struktura dysku C:](#4-struktura-dysku-c)
5. [Sklep z aplikacjami](#5-sklep-z-aplikacjami)
6. [Publikowanie aplikacji w Sklepie](#6-publikowanie-aplikacji-w-sklepie)
7. [API dla twórców aplikacji](#7-api-dla-twórców-aplikacji)
8. [Konsola i skrypty .bat](#8-konsola-i-skrypty-bat)
9. [Integracja z Dyskiem Google](#9-integracja-z-dyskiem-google)
10. [Skróty klawiszowe](#10-skróty-klawiszowe)
11. [Limity](#11-limity)
12. [Rozwiązywanie problemów](#12-rozwiązywanie-problemów)
13. [Aktualizacje](#13-aktualizacje)
14. [Struktura repozytorium](#14-struktura-repozytorium)
15. [Prywatność i licencja](#15-prywatność-i-licencja)

---

## 1. Czym jest, a czym nie jest

| Jest | Nie jest |
|---|---|
| Symulacją pulpitu w przeglądarce | Rzeczywistym systemem operacyjnym |
| Aplikacją w 100% po stronie klienta | Usługą chmurową z gwarancją SLA |
| Menedżerem własnego, wirtualnego systemu plików | Menedżerem plików na Twoim komputerze |
| Środowiskiem dla aplikacji HTML w izolowanej ramce | Pełnoprawną przeglądarką internetową |

Dane żyją w pamięci przeglądarki (`localStorage` + `IndexedDB`) oraz — opcjonalnie —
na **Twoim własnym** Dysku Google. Autor nie ma do nich dostępu.

---

## 2. Uruchomienie

### Online

Otwórz https://wilczur7.github.io/pulpitos/ — nic nie trzeba instalować.

### Lokalnie

```bash
git clone https://github.com/wilczur7/pulpitos.git
cd pulpitos
python -m http.server 8000
```

Następnie `http://localhost:8000`.

> Autoryzacja Google wymaga strony serwowanej przez **HTTP(S)**. Otwarcie pliku
> z dysku (`file://`) uniemożliwi logowanie do Dysku Google.

### Tryb awaryjny

Jeśli system nie wystartuje, na ekranie ładowania pojawią się przyciski
**Tryb awaryjny**, **Wyczyść pamięć** i **Spróbuj ponownie**. Tryb awaryjny uruchamia
system na świeżym stanie, **nie kasując** Twoich danych. Skrót: `index.html#safe`.

---

## 3. Możliwości

### Pulpit i okna
- Ikony na **siatce kanonicznej** (stała liczba kolumn × wierszy) — ten sam układ
  na każdym ekranie, rozmiar kafelka dopasowuje się do rozdzielczości.
- Swobodne przestawianie ikon — przytrzymaj **Shift** przy upuszczaniu.
- Zaznaczanie prostokątem, `Ctrl` / `Shift` przy zaznaczaniu, przeciąganie między oknami.
- Przyciąganie okien: połówki (krawędzie boczne), ćwiartki (narożniki), maksymalizacja (góra).
- Zmaksymalizowane okno ma węższy pasek tytułu i nie rysuje akcentowej obwódki.
- Motyw ciemny / jasny / automatyczny, kolory akcentu, tapety systemowe i własne.

### Pasek zadań i menu Start
- Przypięte aplikacje, uruchomione okna, wyszukiwarka.
- Zasobnik: synchronizacja, konto, dźwięk, zegar z kalendarzem, „Pokaż pulpit”.
- Menu Start: kolejność aplikacji **ostatnio używane / najczęściej używane / alfabetycznie**
  (Ustawienia → Personalizacja), ostatnio używane pliki i foldery, przypięte elementy.
- „Wszystkie aplikacje” → trzy sekcje: **Google**, **systemowe**, **HTML**.
- Kliknięcie nazwy użytkownika → panel szybkich akcji profilu.
- Menu zasilania: **Uruchom ponownie**, **Zamknij**, **Wyloguj**.

### Eksplorator plików
- Dyski `C:` (lokalny) i `Z:` (Google Drive), Ten komputer, Kosz.
- Widok siatki i listy, sortowanie (**foldery zawsze na górze**), kolumny, miniatury.
- Schowek, zmiana nazwy (`F2` lub wolny dwuklik na nazwie), właściwości, ikony.
- Import z komputera (przycisk lub przeciągnięcie na okno).
- Banery kontekstowe: skrypty `.bat`, strony WWW, muzyka, wideo, zdjęcia.
- Playlista dla folderu z plikami audio, pobieranie folderów jako `.zip`.
- Upuszczanie plików na **skrót folderu** działa jak na folder.

### Aplikacje systemowe

| Aplikacja | Opis |
|---|---|
| Notatnik | Tekst + podgląd Markdown, autozapis, `Ctrl+S`, „Zapisz jako” |
| Konsola (CMD) | Ponad 60 poleceń, historia, uzupełnianie `Tab`, silnik `.bat` |
| Edytor skryptów | Podświetlana składnia, ściągawka poleceń, uruchamianie |
| Muzyka | Playlista z folderu, losowość, powtarzanie, szukajka |
| Wideo | Playlista, pełny ekran, picture-in-picture |
| Zdjęcia | Galeria leniwa, podgląd obrazu, zoom, obrót, „Ustaw jako tapetę” |
| Przeglądarka | Karty, pasek adresu z podpowiedziami, zakładki, historia |
| Sklep z aplikacjami | Publiczny katalog, kategorie, metadane, aktualizacje |
| Ustawienia | Osiem zakładek konfiguracyjnych |

### Aplikacje użytkownika (HTML)
Instalowane z pliku, ze Sklepu lub przez wklejenie kodu. Uruchamiane w **izolowanej
ramce**, z dostępem do systemu wyłącznie przez most API. Każda ma własną ikonę,
rozmiar okna, trwały stan (`appdata`) i akcje szybkie na pasku zadań.

---

## 4. Struktura dysku C:

```
C:\
├── aplikacje\           pliki .html zainstalowanych aplikacji
│   └── appdata\         stan aplikacji (JSON per aplikacja)
├── użytkownik\
│   ├── pulpit\
│   ├── dokumenty\
│   ├── pobrane\
│   ├── zdjęcia\
│   ├── muzyka\
│   ├── wideo\
│   └── strony www\      skróty internetowe
└── system\
    ├── logs\            dziennik zdarzeń, logi skryptów z tła
    ├── config\
    └── skrypty\         gotowe skrypty .bat
```

Uszkodzoną strukturę odtwarza **Ustawienia → System → Napraw system plików i ikony**
(lub polecenie `repair`). Naprawa nie usuwa danych użytkownika.

---

## 5. Sklep z aplikacjami

Sklep czyta **publiczny katalog** w tym repozytorium:

```
https://github.com/wilczur7/pulpitos/tree/main/store
```

- **Tylko odczyt.** PulpitOS nic tam nie zapisuje i **nie używa tokenu**.
- Katalog jest publiczny, ale **zapis ma wyłącznie właściciel repozytorium**.
- Źródła pobierania: **GitHub Pages** → **raw.githubusercontent** → **GitHub API**.
  Pages nie ma limitów; API ma 60 zapytań/h na IP, dlatego warto utrzymywać `store/index.json`.
- Stan „zainstalowana / aktualizacja” wynika z **faktycznego stanu systemu**,
  porównywanego po `sha` pliku lub polu `version`.
- Przy starcie system po cichu sprawdza aktualizacje (jedno zapytanie, w czasie
  bezczynności, z limitem czasu) i powiadamia, jeśli coś jest do aktualizacji.
- Przy instalacji wybierasz: **skrót na pulpicie** i **uruchom po instalacji**.

---

## 6. Publikowanie aplikacji w Sklepie

### Kategoria — znacznik w nazwie pliku

| Plik w `store/` | Nazwa wyświetlana | Kategorie |
|---|---|---|
| `~Gry~Snake.html` | Snake | Gry |
| `~Gry~~Arcade~Snake.html` | Snake | Gry, Arcade |
| `Kalkulator ~Narzędzia~.html` | Kalkulator | Narzędzia |
| `Notatki.html` | Notatki | Bez kategorii |

Znaczniki są **wyłącznie metadaną** — nie pojawiają się w nazwie aplikacji,
na pulpicie, w menu Start ani w pobieranym pliku. Identyfikator liczony jest
z nazwy bez kategorii, więc dopisanie kategorii później nie wymusza reinstalacji.

### Metadane — blok na początku pliku

```html
<!-- PULPITOS-META
{
  "name": "Snake",
  "desc": "Klasyczny wąż z tablicą rekordów i poziomami prędkości.",
  "version": "1.3",
  "icon": "cmd",
  "win": { "w": 620, "h": 700, "minW": 420, "minH": 480 }
}
/PULPITOS-META -->
<!DOCTYPE html>
<html lang="pl">
...
```

| Pole | Znaczenie |
|---|---|
| `name` | Nazwa wyświetlana |
| `desc` | Opis w karcie Sklepu i przy instalacji |
| `version` | Podstawa wykrywania aktualizacji |
| `icon` | Preset PulpitOS **lub** `data:image/png;base64,…` |
| `win` | `w`, `h`, `minW`, `minH` |

Ikona trafia do profilu aplikacji, więc jest spójna **w całym systemie**.
Obsługiwany jest też zapis liniowy (`name: Snake`) oraz starszy `<!-- pulpitos:{…} -->`.

Presety ikon: `apphtml`, `code`, `cmd`, `bat`, `notepad`, `settings`, `docs`, `browser`,
`globe`, `link`, `drive`, `cloudpc`, `photos`, `image`, `music`, `video`, `audio`,
`pdf`, `zip`, `text`, `file`, `upload`, `hdd`, `pc`, `trash`, `account`, `logo`
oraz warianty folderów (`folderApps`, `folderCode`, `folderWeb`, …).

### Manifest `store/index.json` (zalecany)

Jeden plik pozwala pobrać katalog **jednym zapytaniem**, bez limitów API:

```json
{
  "updated": "2026-12-15",
  "apps": [
    {
      "id": "snake",
      "name": "Snake",
      "file": "~Gry~Snake.html",
      "desc": "Klasyczny wąż z tablicą rekordów.",
      "version": "1.3",
      "icon": "cmd",
      "win": { "w": 620, "h": 700 }
    }
  ]
}
```

Bez manifestu Sklep wylistuje pliki przez GitHub API i dociągnie metadane leniwie
(maks. 3 równolegle, z cache w przeglądarce).

---

## 7. API dla twórców aplikacji

Aplikacja to **jeden plik `.html`**. System ładuje go do `<iframe sandbox>`
i wyświetla w oknie. Zero zależności, zero kroku budowania.

Pełna, interaktywna dokumentacja z poligonem: **`api.html`** obok `index.html`.
Wersja tekstowa w systemie: `C:\system\… → API dla twórców aplikacji`.

### Klient mostu

```html
<script>
const OS = (function () {
  let i = 0; const p = {}, ev = {};
  addEventListener('message', function (e) {
    const d = e.data;
    if (!d || d.channel !== 'pulpitos') return;
    if (d.id != null && p[d.id]) {
      const f = p[d.id]; delete p[d.id];
      d.ok ? f.res(d.result) : f.rej(new Error(d.error));
    } else if (d.event && ev[d.event]) {
      ev[d.event].forEach(f => f(d.data));
    }
  });
  return {
    call(method, params) {
      return new Promise((res, rej) => {
        const id = ++i; p[id] = { res, rej };
        parent.postMessage({ channel: 'pulpitos', id, method, params: params || {} }, '*');
      });
    },
    on(name, fn) { (ev[name] = ev[name] || []).push(fn); }
  };
})();

OS.on('ready', async (info) => {
  await OS.call('apps.window', {
    width: 900, height: 640, minWidth: 480, minHeight: 360,
    resizable: true, applyNow: true
  });
  const r = await OS.call('app.state', { key: 'main' });
  console.log(r.data);
});
</script>
```

### Grupy metod

| Grupa | Metody |
|---|---|
| `system` | `info`, `theme`, `icons`, `log`, `repair` |
| `fs` | `list`, `stat`, `search`, `read`, `readBlob`, `write`, `writeBlob`, `create`, `rename`, `move`, `setIcon`, `delete`, `restore`, `purge` |
| `app` | `state({key[,value]})` |
| `desktop` | `icons`, `appShortcut`, `sysIcon`, `shortcut`, `urlShortcut`, `urlShortcuts`, `wallpaper`, `arrange` |
| `apps` | `list`, `open`, `edit`, `delete`, `window`, `pin`, `unpin`, `quickActions`, `download` |
| `windows` | `setTitle`, `getSize`, `setSize`, `maximize`, `minimize`, `close` |
| `ui` | `toast`, `confirm`, `prompt`, `pickIcon` |
| `drive` | `status`, `sync`, `upload` |
| `bat` | `list`, `run`, `exec` |

### Zdarzenia

`ready` · `theme.change` · `quickAction` · `file.open` · `fs.change` · `drive.change`

### Stan aplikacji

```js
await OS.call('app.state', { key: 'scores', value: [{ name: 'Jan', score: 120 }] });
const r = await OS.call('app.state', { key: 'scores' });
// r.value  → surowy tekst
// r.json   → sparsowany obiekt lub null
// r.data   → json, a gdy nie-JSON: value   ← używaj tego
// r.exists → czy plik stanu istnieje
```

Plik trafia do `C:\aplikacje\appdata\<Aplikacja>\<key>.json`, jest synchronizowany
z Dyskiem Google i **przetrwa aktualizację aplikacji**.

### Cztery pułapki

1. **`localStorage` rzuca `SecurityError`** — ramka nie ma `allow-same-origin`.
   Używaj `app.state`.
2. **Wywołuj API dopiero po `ready`** — wcześniej most może nie odpowiadać.
3. **`app.state` zwraca tekst w `value`** — czytaj `r.data` albo `r.json`.
4. **Rozmiar okna wymaga `applyNow: true`** — inaczej zapisze się dopiero
   na kolejne uruchomienie.

> Ikony profilu aplikacji **nie zmienisz** jednym wywołaniem z kodu — nie ma
> `apps.setIcon`. Ustaw ją w metadanych przy instalacji albo użyj `fs.setIcon`
> na węźle (pliku, folderu, skrócie).

---

## 8. Konsola i skrypty .bat

Uruchamianie: dwuklik na `.bat` · PPM → **Uruchom** · `run plik.bat` ·
`runbg plik.bat` (w tle, z logiem) · `Ctrl+Enter` w edytorze.

```bat
@echo off
title Mój skrypt
set N=1
:start
echo Krok %N% z 5
set /a N=%N%+1
if "%N%"=="6" goto koniec
sleep 300
goto start
:koniec
if exist dokumenty\Kopia echo Folder istnieje.
ask Skopiować dane? (tak/nie)
if /i "%ANSWER%"=="tak" call inny.bat
msg Gotowe.
exit /b 0
```

Obsługiwane: `@echo off`, `rem`, `::`, `:etykieta`, `goto`, `if [not] exist`,
`if defined`, `if errorlevel`, `if /i "=="/"!="`, `else`, `call`, `set`, `set /a`,
`set /p`, `pause`, `exit /b`, argumenty `%1…%9`, `%~dp0`.

Zmienne wbudowane: `%CD%`, `%DATE%`, `%TIME%`, `%RANDOM%`, `%ERRORLEVEL%`,
`%USERNAME%`, `%VER%`, `%ANSWER%`, `%SCRIPTDIR%`.

Wybrane polecenia: `help`, `cd`, `ls`/`dir`, `tree`, `cat`, `mkdir`, `touch`,
`write`, `rm`, `mv`, `cp`, `rename`, `open`, `url`, `shortcut`, `download`,
`run`, `runbg`, `batedit`, `ask`, `msg`, `clip`, `tasklist`, `kill`, `icon`,
`repair`, `apps`, `pin`, `settings`, `theme`, `accent`, `wallpaper`, `sound`,
`drive`, `export`, `sysinfo`, `history`, `js`, `reset`.

Pełna lista: `help`. Opis pojedynczego: `help <polecenie>`.

---

## 9. Integracja z Dyskiem Google

### Zakresy uprawnień

| Tryb | Zakresy | Co daje |
|---|---|---|
| **Ograniczony** | `drive.file` | Tylko pliki utworzone przez PulpitOS; bez danych profilu (jedynie quota) |
| **Pełny** | `drive` + `openid email profile` | Cała struktura Dysku, backup C:, nazwa / e-mail / avatar |

Zmiana zakresu odwołuje wcześniejsze uprawnienia i wymaga ponownego połączenia.

### Co trafia na Dysk

Wyłącznie do folderu **`PulpitOS`** w katalogu głównym Twojego Dysku:

- `pulpitos-config.json` — konfiguracja, pulpit, metadane plików, stan aplikacji,
  kolejność menu Start i statystyka użycia, zakładki i historia,
- kopie zapasowe dysku `C:` (znacznik `pulpitosMirror`, niewidoczne na `Z:`),
- `Aplikacje/` — pliki `.html` zainstalowanych aplikacji,
- plik tapety, jeśli synchronizacja tapety jest włączona.

Struktura folderów z prawdziwego Dysku jest odtwarzana **1:1**.

### Synchronizacja

- **Po zalogowaniu** — pełna synchronizacja startuje automatycznie.
- **Dynamiczna** — po operacjach na plikach (zbiorczo, z opóźnieniem).
- **Okresowa** — co N minut, tylko gdy system jest bezczynny.
- **Przy zamykaniu** — menu Start → Zamknij / Wyloguj. Zamknięcie samej karty
  może nie zdążyć dokończyć zapisu.

### Tryb chmurowy

Dane tylko na Dysku Google; pamięć lokalna czyszczona przy zamknięciu systemu
i przy kolejnym starcie. Włączenie trybu **wyłącza i blokuje** automatyczne
ponowne logowanie — po restarcie logujesz się świadomie, zanim dane wrócą z chmury.

### Własny Client ID

1. `console.cloud.google.com` → nowy projekt
2. Włącz **Google Drive API**
3. Ekran zgody OAuth → dodaj siebie jako **testera**
4. Identyfikator klienta OAuth → typ **Aplikacja internetowa**
5. Autoryzowane źródła JS: adres, pod którym działa system
6. Wklej Client ID w **Ustawienia → Dysk Google**

> Aplikacja ma status `Unverified` (development / testing). Użytkownicy spoza listy
> testerów zobaczą ostrzeżenie Google. Przy tym statusie i zakresie `drive`
> Google **nie pokazuje ekranu z odhaczalnymi checkboxami** — akceptujesz całość
> albo nic. Dlatego wybór zakresu odbywa się w oknie zgody **wewnątrz PulpitOS**.
>
> **Klucz API nie jest potrzebny** — używany jest wyłącznie OAuth Client ID.

---

## 10. Skróty klawiszowe

### Pulpit i eksplorator

| Klawisz | Akcja |
|---|---|
| `Del` | Przenieś do kosza |
| `F2` | Zmień nazwę |
| `F5` | Odśwież |
| `Enter` | Otwórz |
| `Backspace` | Katalog wyżej (eksplorator) |
| `Ctrl+A` / `C` / `X` / `V` | Zaznacz / kopiuj / wytnij / wklej |
| `Ctrl+Shift+N` | Nowy skrót |
| `Shift` przy upuszczaniu | Swobodna pozycja ikony |
| `Esc` | Anuluj przeciąganie / zamknij menu |
| wolny dwuklik na nazwie | Zmiana nazwy |

### Notatnik, edytor, konsola

`Ctrl+S` zapisz · `Ctrl+Enter` (edytor `.bat`) zapisz i uruchom · `Tab` wcięcie ·
`↑`/`↓` historia konsoli · `Tab` uzupełnianie · `Ctrl+L` wyczyść · `Ctrl+C` przerwij

---

## 11. Limity

| Zasób | Limit |
|---|---|
| Kod aplikacji HTML | 8 MB |
| `fs.read` | 16 MB |
| Zapis binarny / wysyłka | 32 MB |
| Import pojedynczego pliku | 80 MB |
| Obraz ikony | 8 MB → skalowany do 128 px |
| Archiwum folderu `.zip` | 4000 elementów / 250 MB |
| Historia konsoli | 150 poleceń |
| Dziennik zdarzeń | 200 wpisów |

Limity aplikacji zmienisz w **Ustawienia → Aplikacje**.

**Wymagania:** nowoczesna przeglądarka z ES2017+, `IndexedDB`, `Pointer Events`,
`backdrop-filter`. Zalecane: aktualny Chrome / Edge / Firefox.

---

## 12. Rozwiązywanie problemów

| Problem | Przyczyna / rozwiązanie |
|---|---|
| System zawiesza się na ładowaniu | Uszkodzony stan lub błąd składni → **Tryb awaryjny**, sprawdź `F12` |
| Logowanie Google nie startuje | Przeglądarka blokuje popupy — zezwól dla tej witryny |
| „Google odrzuca autoryzację” | Strona otwarta przez `file://` → uruchom `python -m http.server` |
| „This app isn’t verified” | Brak Cię na liście testerów w Google Cloud |
| Ekran zgody bez checkboxów | Status `Unverified` + zakres `drive` — to polityka Google |
| Strona nie działa w przeglądarce systemowej | `X-Frame-Options` / CSP → otworzy się w nowej karcie |
| Dane znikają po restarcie | Wyczyszczona pamięć lub tryb chmurowy → włącz synchronizację |
| Ikony pulpitu rozjechane | Ustawienia → Eksplorator → **Przywróć siatkę** / **Dopasuj do ekranu** |
| Aplikacja nie czyta stanu | Użyj `r.data` / `r.json` zamiast `r.value` |
| „Pamięć localStorage jest pełna” | Wyślij pliki na Dysk lub opróżnij kosz |

---

## 13. Aktualizacje

Aktualizacje są dostarczane jako **skrypty Pythona**, które modyfikują istniejący
plik HTML — bez podmiany całego systemu.

```bash
python pulpitos_startmenu.py index.html
```

Skrypt:

- tworzy **kopię zapasową** oryginału,
- stosuje łaty z kotwicami odpornymi na różnice wcięć,
- **waliduje składnię** każdego bloku `<script>` (`node --check`, jeśli Node.js jest dostępny),
- wypisuje raport: co zastosowane, co pominięte, jaka wersja faktycznie
  znalazła się w zapisanym pliku,
- **nie zapisuje** pliku, jeśli walidacja się nie powiedzie,
- zatrzymuje okno konsoli, żeby log dało się przeczytać.

Wymagania: **Python 3.8+** (tkinter do okna wyboru pliku). Opcjonalnie **Node.js**.

```bash
python pulpitos_startmenu.py              # okno wyboru pliku
python pulpitos_startmenu.py index.html   # CLI
```

---

## 14. Struktura repozytorium

```
pulpitos/
├── index.html          cała aplikacja (HTML + CSS + JS w jednym pliku)
├── api.html            interaktywna dokumentacja API dla twórców aplikacji
├── privacy.html        Polityka Prywatności
├── terms.html          Regulamin korzystania
├── store/              publiczny katalog aplikacji (tylko odczyt)
│   ├── index.json      manifest katalogu (zalecany)
│   ├── ~Gry~Snake.html
│   └── ...
└── README.md
```

---

## 15. Prywatność i licencja

- Brak analityki, telemetrii, reklam i śledzenia.
- Brak własnych ciasteczek marketingowych.
- Token dostępu Google żyje **wyłącznie w pamięci karty przeglądarki** (~1 h),
  nie jest zapisywany w `localStorage` ani wysyłany do autora.
- Dane trafiają tylko do **Google LLC** (w zakresie autoryzowanym przez Ciebie)
  oraz do operatora publicznego katalogu aplikacji przy korzystaniu ze Sklepu.
- Wykorzystanie danych z API Google jest zgodne z *Google API Services User Data Policy*,
  w tym z wymogami *Limited Use*.

Pełne dokumenty:
[Polityka Prywatności](https://wilczur7.github.io/pulpitos/privacy.html) ·
[Regulamin](https://wilczur7.github.io/pulpitos/terms.html)

**Licencja:** prawa autorskie do kodu, grafiki, interfejsu i koncepcji PulpitOS
przysługują Pawłowi Wilczewskiemu. Użytkownik otrzymuje nieodpłatną, niewyłączną
licencję do celów **osobistych, niekomercyjnych**. Prawa do aplikacji z katalogu
przysługują ich twórcom. Znaki towarowe Google i innych podmiotów należą
do ich właścicieli.

Aplikacja jest dostarczana „as is”, bez gwarancji. Autor nie odpowiada za utratę
danych wynikającą z wyczyszczenia pamięci przeglądarki, awarii sprzętu ani
za działanie aplikacji HTML zainstalowanych przez Użytkownika.

---

## Kontakt

**Paweł Wilczewski** · wilczewski.pw@gmail.com
Zgłoszenia błędów i propozycje: [Issues](https://github.com/wilczur7/pulpitos/issues)

---

*PulpitOS © 2026 Paweł Wilczewski*
