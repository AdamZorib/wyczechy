# Wyczechy · Kronika wsi

Wydanie trzecie z 20 grudnia 2026 r. dla [adamzorib.github.io/wyczechy](https://adamzorib.github.io/wyczechy/). Podstawą była publiczna wersja repozytorium `adamzorib/wyczechy` z rewizji `0c1efd533ce20b69e5f2554a916631177719e409`. Przygotowano pełną kopię do publikacji. Nie zmieniano repozytorium ani konfiguracji GitHub Pages.

Rozpakuj ZIP i otwórz `index.html`. Opowieść jest w `opowiesc.html`. Oba dokumenty działają lokalnie. Podczas czytania z telefonu najwygodniej korzystać ze strony opublikowanej na GitHub Pages. Dostęp do internetu jest potrzebny do otwierania zewnętrznych źródeł i stron sąsiednich miejscowości.

## Polecenie dla Claude Code

Otwórz Claude Code w lokalnym repozytorium `wyczechy` i wskaż mu rozpakowany folder.

> Zaktualizuj stronę adamzorib/wyczechy na GitHub Pages z folderu Wyczechy-Kronika-2026-12-20. Sprawdź najpierw adres repozytorium, gałąź publikacji, aktualną wersję i git status. Porównaj stan repozytorium z rewizją bazową podaną w README. Zachowaj nowsze materiały i lokalne zmiany. Przenieś zawartość folderu do głównego katalogu obecnej strony, razem z assets i narzedzia. Zachowaj .nojekyll, .git, CNAME i obecną konfigurację Pages. Nie twórz dodatkowego poziomu katalogów, nie dodawaj ZIP-a. Uruchom python3 narzedzia/eksport.py i python3 narzedzia/sprawdz.py. Przejrzyj git diff, zatwierdź wyłącznie zmiany kroniki i wypchnij na gałąź publikacji bez force push. Po wdrożeniu sprawdź stronę główną, opowiesc.html, #wiecha, #trakt, #dowozy, #doc-leksykon1930, galerię oraz filtr bibliografii. Na koniec podaj adres strony i identyfikator commitu.

## Co się zmieniło

- Kronika zawiera 6 głównych części, kalendarium, indeks, wskazówki genealogiczne, schemat okolicy, interaktywny arkusz z 1935 roku, streszczenie niemieckie i 51 materiałów w czytelni. Wyszukiwanie tekstowe działa pod Ctrl+K lub Cmd+K. Spis 126 źródeł ma własną wyszukiwarkę i filtry. Numer można wpisać np. jako `#93`.
- Opowieść ma prolog, 16 rozdziałów i epilog, około 6,4 tys. słów. Czas 30–35 minut odnosi się do cichej lektury w tempie mniej więcej 180–210 słów na minutę. Kliknięcie przypisu otwiera tę samą pozycję w kronice. Zachowano dawne identyfikatory rozdziałów i źródeł dla istniejących linków.
- Do bibliografii dopisano pozycje 91–108. Wśród nich są dokumentacja budowy szkoły, doniesienia niemieckie, prasa regionalna z lat 1967–2001 i gminny plan funduszu po zmianach z grudnia 2026 roku. Rozszerzono opisy pozycji 34, 61, 74 i 82.
- Nowe reprodukcje to dwie strony wydania Paula Panskego z 1921 roku, dwie strony pruskiego wykazu szkół według stanu z 1 maja 1927 roku i strona 18 leksykonu gmin z 1930 roku. Pliki zawierają całe strony. W podglądach zestawiono fragmenty tych samych stron. Podświetlenie wiersza w powiększeniu i punkty na mapie są pomocą redakcyjną. Oryginał otwiera się bez oznaczeń.
- Materiały oznaczone jako AKTA prowadzą do opisów archiwalnych. Pozycje 15, 38, 43, 44 i 49 zachowują status do ponownego sprawdzenia. Część starszych wydań gazet odczytano z tekstu cyfrowego. Biblioteki cyfrowe mogą czasowo nie udostępniać pliku, zmienić czytnik lub numer strony podany w adresie. Dlatego w opisach zachowano daty, strony i sygnatury.

## Na co uważać przy dalszej redakcji

1. Edycja Panskego w dokumencie 141 zawiera dwa różne lata. W datacji redakcyjnej przy 1382 roku jest pytajnik. Tożsamość obu Clawsów jest hipotezą.
2. Wykaz z 1927 roku podaje 178 osób na obszarze dworskim. Leksykon z 1930 roku obejmuje 275 osób według tego samego spisu z 1925 roku, ale w późniejszych granicach gminy.
3. Notatka z 16 grudnia 1937 roku informuje o zawieszeniu wiechy na nowej szkole. Data rozpoczęcia zajęć wymaga osobnego dowodu.
4. Relacja z sierpnia 1977 roku wymienia kompleks rolny Wyczechy. Nie lokalizuje fotografii przy pałacu. Plany budowlane z 1974 roku i przetarg z 1995 roku nie przesądzają o ich realizacji.
5. Na s. 147 raportu za 2025 rok w sześciu wierszach jest łącznie 59 dowożonych dzieci. W rubryce zbiorczej widnieje 61. Obie liczby widnieją w kronice.

## Pliki i testy

Treść główna jest w `index.html`, opowieść w `opowiesc.html`, style w `style.css` i bezpośrednio w pliku opowieści, a funkcje interaktywne w `script.js`. Adresy zasobów są względne. Serwis nie wymaga kompilacji, bazy danych ani klucza API.

Po zmianie źródeł w `index.html` zaktualizuj odpowiednie miejsca w opowieści. Następnie w głównym folderze wykonaj oba polecenia. Wystarczy Python 3 ze standardową biblioteką.

```sh
python3 narzedzia/eksport.py
python3 narzedzia/sprawdz.py
```

Pierwszy skrypt odświeża `Kronika.md` oraz `Zrodla.csv` (UTF-8, separator średnikowy). Drugi sprawdza lokalne odsyłacze i pliki, numerację przypisów, kolejność rozdziałów i skanów, teksty alternatywne oraz zgodność eksportu. Nie pobiera zewnętrznych publikacji. Do podglądu przez HTTP można użyć `python3 -m http.server 8000`.

## Autorstwo i licencje

- Widokówka [Gruss aus Geglenfelde](https://commons.wikimedia.org/wiki/File:Obrazzwyczechff.jpg) udostępniona przez JakubEdit oraz fotografia [Rittergut Geglenfelde](https://commons.wikimedia.org/wiki/File:Rittergut_Geglenfelde.jpg) autorstwa VManteuffel z 2 sierpnia 2009 r. pochodzą z Wikimedia Commons. Dostosowano rozmiary i zapisano jako WebP. Na podstawie pocztówki wykonano z pomocą AI ilustrację otwierającą stronę. Kolorystyka, postacie i otoczenie są wyobrażone. Pocztówka i ilustracja są dostępne na licencji [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), fotografia pałacu na licencji [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). Mapa jest schematem. Pod każdym skanem umieszczono odesłanie do publikacji źródłowej. Zachowaj te podpisy przy dalszej redakcji.
- Zbiory do nowych reprodukcji pochodzą z Kujawsko-Pomorskiej Biblioteki Cyfrowej, Wielkopolskiej Biblioteki Cyfrowej i Biblioteki Elbląskiej przez Internet Archive. Dokładne opisy są przy pozycjach 61, 34 i 74. W repozytorium zachowaj podpisy i odsyłacze.
- Kroje Cormorant Garamond, Lora i DM Sans są dostarczane z odpowiednimi licencjami OFL w katalogu `assets`.
