<p align="center">
  <img src="assets/banner.jpg" width="100%" alt="Schedule I Polska">
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=32&duration=3000&pause=1500&color=39FF14&center=true&vCenter=true&width=650&lines=Spolszczenie_Schedule_I">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/WERSJA-v0.4.9-39FF14?style=for-the-badge&labelColor=161b22">
  <img src="https://img.shields.io/badge/JĘZYK-POLSKI-39FF14?style=for-the-badge&labelColor=161b22">
  <img src="https://img.shields.io/badge/MOD_LOADER-NIEWYMAGANY-39FF14?style=for-the-badge&labelColor=161b22">
</p>

<p align="center">
  <b>Hyland Point. Teraz po polsku.</b>
</p>

<p align="center">
  <a href="#-o-projekcie">O projekcie</a> •
  <a href="#-pobieranie">Pobieranie</a> •
  <a href="#-instalacja">Instalacja</a> •
  <a href="#-odinstalowanie">Odinstalowanie</a> •
  <a href="#-współpraca">Współpraca</a>
</p>

---

## 🟢 O projekcie

Nieoficjalne spolszczenie gry **Schedule I**, dodające 
język polski bezpośrednio do menu ustawień gry, 
bez zastępowania oryginalnych języków.

Projekt nie wymaga instalacji mod loaderów, takich 
jak MelonLoader czy BepInEx.

Naszym celem jest zapewnienie kompletnego, naturalnego 
i regularnie aktualizowanego tłumaczenia, które pozwoli 
cieszyć się rozgrywką w języku polskim.

### Najważniejsze funkcje

- [x] Język polski dostępny w ustawieniach gry.
- [x] Zachowanie oryginalnych wersji językowych.
- [x] Brak konieczności instalowania mod loaderów.
- [x] Prosta instalacja poprzez wypakowanie archiwum.
- [x] Możliwość przywrócenia oryginalnych plików.

---

## 🟢 Pobieranie

<p align="center">
  <img src="https://img.shields.io/badge/AKTUALNA_WERSJA-v0.4.9-39FF14?style=for-the-badge&labelColor=161b22">
</p>

Najnowszą wersję spolszczenia znajdziesz 
w zakładce **Releases** tego repozytorium.

> [!NOTE]
> Projekt jest w trakcie rozwoju. Niektóre elementy 
> gry mogą nadal występować w języku angielskim.

---

## 🟢 Instalacja

1. Pobierz najnowszą wersję spolszczenia 
   z zakładki **Releases**.
2. Zamknij grę Schedule I.
3. Otwórz bibliotekę Steam.
4. Kliknij prawym przyciskiem myszy na Schedule I.
5. Wybierz **Zarządzaj → Przeglądaj pliki lokalne**.
6. Wypakuj zawartość pobranego archiwum ZIP 
   bezpośrednio do głównego katalogu gry.
7. Potwierdź zastąpienie istniejących plików.
8. Uruchom grę.
9. Przejdź do ustawień i wybierz język polski.

> [!TIP]
> Archiwum zawiera gotową strukturę katalogów.
> Nie musisz ręcznie przenosić poszczególnych plików 
> ani instalować dodatkowego oprogramowania.

<p align="center">
  <b>Gotowe! Witamy w polskim Hyland Point.</b>
</p>

---

## 🟢 Odinstalowanie

1. Zmień język gry na angielski.
2. Zamknij grę.
3. Otwórz główny katalog gry.
4. Przejdź do folderu:

   `Schedule I_Data/StreamingAssets/aa/StandaloneWindows64/`

5. Usuń następujące trzy pliki:

   - `localization-string-tables-polski_assets_all.bundle`
   - `localization-string-tables-polish(pl)_assets_all.bundle`
   - `localization-locales-polish.bundle`

6. Wróć do folderu:

   `Schedule I_Data/StreamingAssets/aa/`

7. Usuń zmodyfikowany plik `catalog.json`.
8. Zmień nazwę `Ori_catalog.json` na `catalog.json`.
9. Uruchom grę.

> [!IMPORTANT]
> Plik `Ori_catalog.json` jest kopią oryginalnego 
> pliku gry. Nie usuwaj go podczas instalacji.

### Alternatywna metoda odinstalowania

W przypadku problemów lub utraty oryginalnego pliku:

1. Otwórz bibliotekę Steam.
2. Kliknij prawym przyciskiem myszy na Schedule I.
3. Wybierz **Właściwości → Zainstalowane pliki**.
4. Kliknij **Sprawdź spójność plików gry**.
5. Poczekaj na zakończenie weryfikacji.
6. Usuń ręcznie trzy pakiety tłumaczenia wymienione 
   w instrukcji odinstalowania.

---

## 🟢 Struktura plików

<details>
<summary><b>📂 Rozwiń strukturę plików spolszczenia</b></summary>

<br>

```text
Schedule I/
└── Schedule I_Data/
    └── StreamingAssets/
        └── aa/
            ├── catalog.json
            ├── Ori_catalog.json
            └── StandaloneWindows64/
                ├── localization-string-tables-polski_assets_all.bundle
                ├── localization-string-tables-polish(pl)_assets_all.bundle
                └── localization-locales-polish.bundle
```

</details>

---

## 🟢 Aktualizacje gry

Aktualizacje Schedule I mogą nadpisać zmodyfikowane 
pliki lub spowodować niekompatybilność spolszczenia.

Przed ponowną instalacją sprawdź dostępność 
kompatybilnej wersji w zakładce **Releases**.

> [!WARNING]
> Nie przywracaj pliku `Ori_catalog.json`, jeśli pochodzi 
> on ze starszej wersji gry. W takim przypadku skorzystaj 
> z weryfikacji spójności plików Steam.

---

## 🟢 Zgłaszanie błędów

Znalazłeś błąd w tłumaczeniu, literówkę, 
nieprzetłumaczony tekst lub problem techniczny?

Zgłoś go w zakładce **Issues**, podając:

- Opis problemu.
- Wersję gry.
- Wersję spolszczenia.
- Zrzut ekranu, jeśli jest dostępny.

Każde zgłoszenie pomaga ulepszyć projekt.

---

## 🟢 Współpraca

**Pomóż stworzyć najlepsze polskie tłumaczenie 
Schedule I!**

Poszukujemy osób chętnych do:

- Tłumaczenia tekstów.
- Korekty językowej.
- Testowania spolszczenia.
- Zgłaszania błędów.
- Rozwoju technicznego projektu.

Chcesz dołączyć? Skorzystaj z zakładki **Issues** 
lub prześlij swoje zmiany poprzez **Pull Requests**.

Każda pomoc jest mile widziana!

---

## 🟢 Informacje prawne

Projekt jest nieoficjalny, niezależny od TVGS 
i nie jest oficjalnie wspierany przez twórców gry.

Wszelkie prawa do oryginalnej gry należą 
do ich prawowitych właścicieli.

---

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&duration=3500&pause=1500&color=39FF14&center=true&vCenter=true&width=600&lines=Tworzone+przez+graczy+dla+graczy.;Dziekujemy+za+wsparcie!">
</p>

<p align="center">
  ⭐ Podoba Ci się projekt? Zostaw gwiazdkę!
</p>
