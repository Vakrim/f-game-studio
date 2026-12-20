<img src="assets/icon.svg" width="64" height="64" alt="">

# f-game-studio

Katalog małych gier przeglądarkowych. Każda gra to osobny folder z plikiem `index.html`. Nie ma frameworka ani budowania: wystarczy HTML, CSS i JavaScript.

Strona działa pod adresem https://vakrim.github.io/f-game-studio/

## Gry

| Gra | Folder | Opis |
|---|---|---|
| Zamki | [`zamki/`](zamki/) | Strategia w czasie rzeczywistym. Pięć poziomów, od trzech do siedmiu zamków. Każdy zamek ma bohatera, ty sterujesz swoim klawiaturą. Żołnierze, łucznicy, domki i mury. Postacie to rysunki dziecka. |
| Dropithmetic | [vakrim.github.io/dropithmetic](https://vakrim.github.io/dropithmetic/) | Bitwa zamków, w której wygrywa ten, kto liczy. Osobne repozytorium. |
| Dupery Junior | [vakrim.github.io/dupery-junior](https://vakrim.github.io/dupery-junior/) | Znajdź złodzieja ciastek wśród zwierząt. Przyjazny dzieciom klon gry Dupery. Osobne repozytorium. |

### Zamki: sterowanie

- `WASD` lub strzałki: ruch rycerza.
- Klik w swojego ludzika albo ramka myszą: zaznaczenie.
- Klik w ziemię lub prawy klik: rozkaz. Jednostki idą i walczą po drodze.
- Zaznaczony ludzik i klik w domek: ludzik chowa się w środku i zarabia szybciej.
- Klik w swój zamek lub obozowisko: panel budowy domków i murów.
- `Esc`: odznaczenie.
- Gdy twój rycerz zginie, `WASD` przesuwa widok.

Przegrywasz dopiero wtedy, gdy stracisz rycerza i wszystkie zamki i obozowiska. Mury wroga nie przepuszczają jednostek w żadną stronę, własne mury przepuszczają.

Wartości jednostek, ceny i czasy są w tabeli `T` i w stałych na górze skryptu w `zamki/index.html`. Test logiki uruchomisz, otwierając `zamki/index.html?selftest`. Tytuł strony zmieni się na `SELFTEST OK`.

## Uruchomienie lokalnie

Otwórz `index.html` w przeglądarce. Jeśli przeglądarka blokuje obrazki z `file://`, uruchom `python3 -m http.server` w głównym folderze.

## Nowa gra

1. Utwórz folder, np. `moja-gra/`, z plikiem `index.html`.
2. Dodaj kartę gry w głównym `index.html`.
3. Wypchnij zmiany na `main`. Strona wdraża się sama.

## Wdrożenie

Workflow [`.github/workflows/pages.yml`](.github/workflows/pages.yml) publikuje całe repozytorium na GitHub Pages przy każdym pushu do `main`. Możesz go też uruchomić ręcznie w zakładce Actions.
