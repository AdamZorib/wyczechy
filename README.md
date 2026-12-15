# Kronika Wyczechów

Strona w języku polskim o Wyczechach, gm. Czarne, pow. człuchowski. Obejmuje sześć rozdziałów, mapę schematyczną, kalendarium, indeks osób, streszczenie niemieckie, 42 materiały w czytelni, listę tropów do sprawdzenia i bibliografię z 90 pozycjami. To wydanie drugie: każde źródło otwarto ponownie, a pod jego opisem zaznaczono, jak je sprawdzono. Działa bez instalowania pakietów. Do czytania lokalnego otwórz plik `index.html` w przeglądarce. Połączenie z internetem jest potrzebne tylko do otwierania zewnętrznych źródeł.

## Publikacja na GitHub Pages

1. Rozpakuj archiwum. Utwórz na GitHubie repozytorium o nazwie np. `wyczechy`. Jeżeli korzystasz z bezpłatnego konta GitHub Free, wybierz publiczne repozytorium.
2. Prześlij zawartość rozpakowanego katalogu do głównego katalogu repozytorium. Obok siebie powinny się znaleźć `index.html`, `script.js`, `style.css` i katalog `assets`. Zatwierdź pliki w gałęzi `main`.
3. Otwórz **Settings → Pages**. W sekcji **Build and deployment** wybierz **Source → Deploy from a branch**. Ustaw **main** i **/ (root)**, po czym kliknij **Save**.
4. Adres opublikowanej strony znajdziesz w zakładce Pages po zakończeniu wdrożenia. Sprawdź, czy widać ilustrację i czy otwierają się skany.

[Instrukcja GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Rozbudowa kroniki

- Główna treść i przypisy znajdują się w `index.html`. Każdy rozdział ma własny element `article` z identyfikatorem. Zachowuj identyfikatory źródeł przy korektach. Odesłania w tekście mają atrybut `data-ref`.
- Plik `opowiesc.html` to narracyjna wersja kroniki do czytania ciągiem. Korzysta z tych samych numerów źródeł i odsyła do `index.html`. Po zmianie faktów w kronice popraw też opowieść.
- Wyszukiwarka, mapa i przeglądarka skanów działają w `script.js`. Wygląd na telefonach, komputerach i wydrukach reguluje `style.css`.
- Kopię tekstu `Kronika.md` i spis źródeł `Zrodla.csv` (separator średnikowy, UTF-8) tworzy z pliku `index.html` polecenie `python3 narzedzia/eksport.py`. Uruchom je po każdej zmianie treści. Numery źródeł są stałe; nowe pozycje dopisuj na końcu.
- W spisie źródeł atrybut `data-check="OTWARTE"` oznacza pozycję, której nie udało się otworzyć ponownie. Filtr „Do ponownego sprawdzenia” pokazuje tylko takie pozycje.
- Nadanie z 1360 r. opisano na podstawie tekstu przywileju w edycji Paula Panskego (źródło 61). W spisach z lat 1885, 1905 i 1910 wieś i obszar dworski mają oddzielne wiersze. Dla spisu z 1925 r. liczba 178 dotyczy samego obszaru dworskiego (źródło 72), a 275 gminy w granicach z 1930 r.
- Przy pozycjach oznaczonych „AKTA” sprawdzono opisy katalogowe. Wskazane teczki i zespół archiwalny to materiał do dalszych badań.
- Podstronę o Biernatce przywołano w bibliografii oraz na mapie. Nie trzeba zmieniać ustawień obecnej strony. Pod mapą są odnośniki do kronik Biernatki, Łoży, Raciniewa i Bińcza.
- Widokówka [Gruss aus Geglenfelde](https://commons.wikimedia.org/wiki/File:Obrazzwyczechff.jpg) udostępniona przez JakubEdit oraz fotografia [Rittergut Geglenfelde](https://commons.wikimedia.org/wiki/File:Rittergut_Geglenfelde.jpg) autorstwa VManteuffel z 2 sierpnia 2009 r. pochodzą z Wikimedia Commons. Dostosowano rozmiary i zapisano jako WebP. Na podstawie pocztówki wykonano z pomocą AI ilustrację otwierającą stronę. Kolorystyka, postacie i otoczenie są wyobrażone. Pocztówka i ilustracja są dostępne na licencji [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), fotografia pałacu na licencji [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). Mapa jest schematem. Pod każdym skanem umieszczono odesłanie do publikacji źródłowej. Zachowaj te podpisy przy dalszej redakcji.
- Pliki krojów Cormorant Garamond, Lora i DM Sans są dostarczane z odpowiednimi licencjami OFL w katalogu `assets`.

Wydanie drugie, grudzień 2026 r.
