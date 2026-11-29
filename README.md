# Maja: Łąkowa Przygoda 🐝

Platformówka w stylu Super Mario Bros z bohaterami „Pszczółki Mai”.
**Jedno źródło gry: `web/index.html`.** Aplikacja Android to cienka powłoka (WebView),
która pakuje ten sam plik do APK – zmieniasz grę w jednym miejscu i aktualizują się obie wersje.

```
web/index.html                 <- CAŁA gra (logika, grafika, dźwięk, sterowanie)
app/                           <- powłoka Androida (WebView)
  src/main/java/.../MainActivity.kt
.github/workflows/build.yml    <- budowanie APK + publikacja w Releases
.github/workflows/pages.yml    <- publikacja web/ na GitHub Pages
```

## Jak działa aktualizacja

Każdy push do `main`:

1. **Build APK** buduje aplikację, wkładając do niej aktualny `web/index.html`, i wrzuca `maja-1.N.apk`
   do zakładki **Releases** (N = numer builda). Nowy APK instaluje się *na wierzch* starego,
   bo ma wyższy `versionCode` i ten sam klucz podpisu (z sekretów `MAJA_KEYSTORE_*` w GitHub Actions).
2. **Deploy web** (tylko gdy zmieniło się coś w `web/`) publikuje stronę na GitHub Pages.

## Pierwsze uruchomienie

1. Wgraj całą zawartość tego folderu do repozytorium (razem z `.github/`).
2. **Settings → Pages → Source: GitHub Actions** (raz) – dla wersji WWW.
3. **Actions** – po kilku minutach w **Releases** pojawi się APK; strona będzie pod
   `https://TWOJ_LOGIN.github.io/NAZWA_REPO/`.
4. Na telefonie otwórz Releases, pobierz APK i zainstaluj. Kolejne wersje: pobierz nowszy APK i instaluj
   bez odinstalowywania.

## Styl graficzny

Grafika jest wzorowana na kreskówce z lat 70./80.: postacie mają ciemny kontur i proporcje z serialu
(Maja ze złotą kręconą grzywką, Gucio – trutek (samiec pszczoły) z brązową czupryną i czerwoną muszką, Alek z opuszczonymi powiekami, chrząszcz z czerwonym szalikiem),
a świat jest „malowany gwaszem” (koniczyny, jaskry, tekstury ziemi). Wszystko rysowane jest w kodzie – w `web/index.html`,
sekcja `STYL`. Kafelki i warstwy tła są rysowane raz do tekstur (`mkTex`), a potem tylko wklejane, żeby gra była płynna.
Na wolnym telefonie gra sama obniża rozdzielczość, a potem włącza tryb lekki (bez dalszych warstw tła).

## Dźwięk

Efekty i muzyka są generowane w kodzie (WebAudio) – bez plików audio. Każdy poziom ma własny, oryginalny motyw
(łąka – skoczny, podziemia – pizzicato, korony drzew – płynne arpeggia, gniazdo – szybki, napięty), są też motywy
ekranu tytułowego, wygranej i końca gry. Przycisk głośnika (lub klawisz **M**) przełącza trzy tryby:
muzyka + efekty → tylko efekty → cisza (wybór jest zapamiętywany). Muzyka cichnie na pauzie i po zmianie karty.
Muzyka ruszy po pierwszym dotknięciu/kliknięciu (wymóg przeglądarek).
Nowe motywy dopiszesz w obiekcie `TRACKS` w `web/index.html` (nuty zapisane tekstem, np. `"E5 . G5 _"`).

## Sterowanie dotykowe

Na telefonie w poziomie gra jest w środku, a po bokach są **marginesy ze sterowaniem** (palce nie zasłaniają gry):

| Układ | Lewy margines | Prawy margines |
|---|---|---|
| **Podzielony** (domyślny) | ◀ na górze, **SKOK** pod spodem | ▶ na górze, **BIEG / STRZAŁ** pod spodem |
| **Klasyczny** | ◀ ▶ obok siebie | **BIEG / STRZAŁ** na górze, **SKOK** pod spodem |

Przycisk ⇄ (w prawym górnym rogu) przełącza układ i zapamiętuje wybór. Obok są: pauza, dźwięk, pełny ekran.
Przyciski to duże, stykające się strefy – można przesuwać palec z ◀ na ▶ bez odrywania.

Płynność: rozdzielczość rysowania jest ograniczona, a gdy telefon nie nadąża, gra sama ją obniża.

## Rozwój lokalny

Otwórz `web/index.html` w przeglądarce – to cała gra. Klawisze: ← → / A D ruch, Spacja / Z / ↑ skok,
Shift / X bieg (z kwiatem strzał), P pauza, M dźwięk, F pełny ekran.

## Uwagi

* Czcionka Fredoka jest pobierana z Google Fonts (APK ma na to uprawnienie INTERNET).
  Bez internetu gra używa czcionki systemowej – wszystko poza tym działa offline.
* Klucz podpisu nie jest trzymany w repo. Ustaw sekrety `MAJA_KEYSTORE_BASE64` (plik `.jks` w base64),
  `MAJA_KEYSTORE_PASSWORD`, `MAJA_KEY_ALIAS`, `MAJA_KEY_PASSWORD`; klucz utworzysz poleceniem
  `keytool -genkeypair -v -keystore maja.jks -alias maja -keyalg RSA -keysize 4096 -validity 10000`.
  Bez sekretów APK nie trafia do Releases.
* GitHub Pages w darmowym planie wymaga publicznego repo. Postacie (Maja, Gucio, Alek, Tekla) są chronione
  prawem autorskim – to gra fanowska; nie publikuj jej w Google Play ani komercyjnie.
