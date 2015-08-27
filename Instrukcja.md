**Instrukcja obsługi narzędzia glam-mnw**

## Uruchomienie
Po upewnieniu się, że na komputerze zainstalowana jest Java, należy pobrać [archiwum repozytorium](https://github.com/wikimedia-pl/glam-mnw/archive/master.zip) a następnie odpalić plik `dist/glam-mnw.jar`. Uwaga: jeśli chcesz przenieść gdzieś plik `.jar` to pamiętaj, że należy też przenieść folder `lib`. Bez niego program nie ruszy.

## Pobieranie danych
Po uruchomieniu w pole `Number` należy podać numer OAI ID. Jest to ten sam numer, który definiuje ID pliku na stronie internetowej (np. 4974 w http://cyfrowe.mnw.art.pl/dmuseion/docmetadata?id=4974). Po wpisaniu numeru klikamy `Load`. Jeśli wszystko poszło dobrze, powinno uzupełnić się pole nazwy pliku oraz wikitext. Pole `Operation Log` powinno przypominać poniższy tekst:

```
Data downloaded. <-- oznacza, że udało się pobrać dane z serwerów MNW, numer jest OK
Getting data for #4974
Getting files...
3 files downloaded. <-- oznacza, że pobrano 3 pliki z serwerów MNW
Done
```

## Uzupełnianie danych
Opis nie zawsze wygeneruje się poprawnie i będzie wymagał poprawek. Aby szybko porównać tekst na stronie internetowej można kliknąć w przycisk `Open in browser`.

### Wybór plików do wysłania
Aby wybrać pliki, które mają zostać wysłane na Commons wejdź do folderu w którym jest plik `.jar`. Powinny się tam pobrać pliki z serwera w ilości wypisanej w logu i w numeracji od `0.jpg`. Zdjęcia, których nie chcemy wysłać należy po prostu usunąć. Na tym etapie można też poprawić pliki, które zostaną wysłane do Commons (chyba, nie sprawdziłem :smile:).

### Nazwa pliku
Nazwa pliku generuje się w formacie `autor - tytuł - __NUMER__ (numer dostępowy).jpg`. Tekst `__NUMER__` zostanie zmieniony na `00`, `01` itd. w przypadku wysyłanie wielu plików. Gdy ograniczasz się do wysłania jednego pliku to najlepiej to po prostu wywalić.

### Opis
Opis to po prostu wikikod. Uwagi:
* Niestety nie udało mi się łatwo pobrać pola `Dział Muzeum`, więc trzeba go przekopiować ze strony do pola `department = `.
* Dokumentacja szablonu {{Artwork}}: https://commons.wikimedia.org/wiki/Template:Artwork.
* Kategorie generują się automatycznie z tagów. Są po polsku, więc nie polecam przesyłania ich na Commons w takiej postaci, ale mogą być przyczynkiem do poszukania odpowiednich kategorii z Commons.

## Wysyłanie
Wpisz hasło, dostaniesz je od Yarla. Program jest podpięty do konta [National Museum Warsaw](https://commons.wikimedia.org/wiki/User:National_Museum_Warsaw). Po kliknięciu `Upload` zdjęcia powinny się przesłać na Commons.

Pamiętaj, aby [koniecznie sprawdzić](https://commons.wikimedia.org/w/index.php?title=Special%3AListFiles&user=National_Museum_Warsaw&ilshowall=1), czy coś nie nie wysypało.