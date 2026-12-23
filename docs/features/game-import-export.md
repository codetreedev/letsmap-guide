# Import i eksport gry

Całą grę możesz pobrać do pliku Excel (XLSX), poprawić i wgrać z powrotem, a także utworzyć z pliku nowe wydarzenie. Robi się to w [panelu organizatora](admin-panel.md#panel-organizatora), na liście wydarzeń.

## Co jest w pliku?

W pliku jest treść gry: ustawienia i zasady wydarzenia, kategorie, punkty, przedmioty, oferty organizatora i aktualności. Zdjęcia, filmy i nagrania nie są zapisane w samym pliku ([jak przenoszą się pliki wydarzenia](features/event-files.md#kopia-wydarzenia-i-plik-gry)).

Do pliku **nie trafiają** drużyny i gracze, ich postępy, oferty między drużynami ani wiadomości do drużyn.

## Jak wyeksportować grę?

Eksportować może tylko **twórca** wydarzenia.

1. Na liście wydarzeń otwórz menu przy wydarzeniu.
2. Wybierz **Eksportuj wydarzenie**. Plik pobierze się na komputer.

Nazwy arkuszy i kolumn zależą od języka panelu (polski albo angielski).

## Jak utworzyć wydarzenie z pliku?

1. Nad listą wydarzeń naciśnij **Import wydarzenia**.
2. Wybierz plik XLSX wyeksportowany z Let's Map (do 10 MB).
3. Podaj swój pseudonim organizatora i naciśnij **Importuj**.

Powstanie nowe wydarzenie. Inne wydarzenia się nie zmienią.

## Jak zastąpić istniejące wydarzenie?

Zastąpić treść może tylko **twórca** wydarzenia.

1. Przy wydarzeniu wybierz **Wgraj plik do wydarzenia**.
2. Wybierz plik.
3. Zdecyduj, czy zaznaczyć **Usuń drużyny i graczy**. Bez zaznaczenia drużyny, gracze i ich kody zaproszeń zostają.
4. Naciśnij **Nadpisz wydarzenie**.

> **Uwaga:** tej operacji nie można cofnąć. Treść i ustawienia wydarzenia zastąpi zawartość pliku. Tak jak przy resecie znikną postępy, wyniki, plecaki, oferty między drużynami, wiadomości do drużyn i ślad GPS – również wtedy, gdy zostawisz uczestników. Przed zmianą wyeksportuj wydarzenie, żeby mieć kopię gry.

Nie można zastąpić wydarzenia, z którego powstała [gra publiczna](features/public-events-authors.md#gry-publiczne-dla-autorów).

## Edycja pliku

- Nie zmieniaj nazw arkuszy ani nagłówków kolumn i nie usuwaj żadnego z arkuszy, także `_Format`.
- Wpisuj same wartości. Formuły nie są obsługiwane.
- Arkusze łączą się przez kolumny z ID, np. **ID kategorii** przy punkcie. Zmieniając ID, popraw je we wszystkich arkuszach.
- Kolumna **Oznaczenie** to stały identyfikator elementu w grze. Nie zmieniaj jej w istniejących wierszach.

## Najczęstsze problemy

- **Panel wskazuje arkusz, wiersz i kolumnę**: popraw wskazaną wartość i wgraj plik ponownie.
- **Plik przekracza limity planu**: zmniejsz liczbę elementów w pliku albo kup wyższy plan dla wydarzenia i wgraj plik ponownie.
- **Plik nie zawiera informacji o wersji formatu albo ma nieobsługiwaną wersję**: wyeksportuj wydarzenie jeszcze raz i użyj nowego pliku.
