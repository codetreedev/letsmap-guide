# Pliki wydarzenia

Zdjęcia, filmy i nagrania możesz wgrać do wydarzenia i wstawić w treść gry, np. do opisu punktu albo do pytania. Każde wydarzenie ma własną bibliotekę plików, dostępną dla organizatorów w aplikacji i w [panelu organizatora](admin-panel.md#panel-organizatora).

> **Uwaga:** wgrane pliki widać w aplikacji od wersji **7.1.0**. W starszej wersji gracz zobaczy zamiast zdjęcia tekst w podwójnych nawiasach, np. `{{image:image-1}}`. Przed grą poproś uczestników o aktualizację aplikacji.

## Jakie pliki można wgrać?

| Rodzaj | Formaty |
|---|---|
| Zdjęcia i obrazy | JPG, PNG, WebP, GIF |
| Filmy | MP4, WebM, MOV |
| Nagrania | MP3, M4A, AAC, OGG, WAV, WEBA |

Przed wysłaniem aplikacja i panel usuwają ze zdjęć i filmów informacje o miejscu, czasie i urządzeniu. Sam obraz się nie zmienia.

> **Wskazówka:** gracze często korzystają z Internetu w telefonie. Krótki film i mniejsze zdjęcie wczytają się szybciej.

## Ile miejsca na pliki?

Miejsce na wszystkie pliki wydarzenia i największy rozmiar jednego pliku zależą od planu wydarzenia:

| Plan | Miejsce na pliki w wydarzeniu | Jeden plik |
|---|---:|---:|
| Minimalny (bezpłatny) | 100 MB | 20 MB |
| Podstawowy | 500 MB | 30 MB |
| Premium | 1 GB | 50 MB |
| Pakiet – Na start | 2 GB | 100 MB |
| Pakiet – W sam raz | 5 GB | 200 MB |
| Pakiet – Na całość | 10 GB | 300 MB |
| Scenariusz XL | 10 GB | 300 MB |

Na górze ekranu **Pliki wydarzenia** widzisz, ile miejsca już zajęto. W [grach publicznych](features/public-events.md#gry-publiczne) nie można wgrywać plików.

## Jak wstawić plik?

Plik możesz wstawić do:

- opisu punktu,
- pytania w [zadaniu punktu](features/point-challenges.md#treść-zadania), także do każdego pytania w punkcie z rodzajem **Kilka zadań**,
- wiadomości po zebraniu punktu,
- opisu przedmiotu.

1. Przy wybranym polu naciśnij **Multimedia** (w panelu organizatora **Wstaw multimedia**).
2. Wybierz plik z biblioteki albo wgraj nowy. Możesz też podać link do pliku w Internecie.
3. Zapisz punkt lub przedmiot.

W aplikacji możesz dodać **Podpis dla gracza**, który pojawi się nad zdjęciem lub odtwarzaczem. Przycisk **Podgląd** pokazuje treść tak, jak zobaczą ją gracze.

Nazwę pliku widzą tylko organizatorzy, więc nie zdradzi ona rozwiązania zagadki.

## Zastępowanie i usuwanie plików

- **Zastąp** podmienia plik wszędzie, gdzie był wstawiony. Nie musisz poprawiać punktów i przedmiotów.
- **Usuń** zabiera plik także ze wszystkich treści. Przed usunięciem zobaczysz listę miejsc, w których jest użyty. Tej operacji nie można cofnąć.

Nazwę pliku zmienisz w aplikacji. Zostaje ona także po zastąpieniu pliku.

## Kopia wydarzenia i plik gry

- **Kopia wydarzenia** ma te same zdjęcia, filmy i nagrania co oryginał. Późniejsze zmiany w jednym wydarzeniu nie wpływają na drugie.
- **Plik gry (XLSX)** nie zawiera samych multimediów. Przy imporcie zostaną dołączone, jeśli jesteś twórcą albo administratorem wydarzenia, z którego pochodzą, i nadal się w nim znajdują. W przeciwnym razie gra się nie zaimportuje, a panel wskaże miejsca, które trzeba poprawić.

## Najczęstsze problemy

- **Gracz widzi `{{image:…}}` zamiast zdjęcia**: ma starszą aplikację i powinien ją zaktualizować.
- **Gracz widzi komunikat, że nie udało się wczytać zdjęcia, nagrania lub filmu**: zwykle to słaby Internet. Warto spróbować ponownie w miejscu z lepszym zasięgiem.
- **Nie można wgrać pliku**: sprawdź format, rozmiar i wolne miejsce. Możesz usunąć niepotrzebne pliki albo wybrać wyższy plan dla wydarzenia.
