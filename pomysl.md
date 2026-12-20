# nasz pomysł

System symuluje licytacje o udział w grach polegających na rzucie monetą. Gracze korzystają wyłącznie z wirtualnych punktów, a dane są zapisywane w Cassandrze bez LWT i zewnętrznych transakcji. Celem jest zbadanie spójności sald i ofert przy jednoczesnych operacjach oraz awariach.

### Zasady licytacji

- Gracz ustawia dla każdej gry maksymalną kwotę, do której jego automat może licytować. Sam limit nie blokuje punktów.
- Automat próbuje przebić aktualnie najwyższą ofertę o 5 punktów. Przed podbiciem sprawdza limit oraz dostępne środki gracza. Nie przebija własnej najwyższej oferty.
- Dla każdego gracza w danej grze rezerwowana jest wartość jego najwyższej oferty, także gdy inny gracz ją przebije. Przy kolejnym podbiciu tego samego gracza rezerwacja rośnie tylko o różnicę. Suma rezerwacji ze wszystkich gier nie powinna przekraczać salda.
- Gracz pozostaje związany swoją najwyższą ofertą do zakończenia danej licytacji. Dzięki temu może zostać wybrany, jeśli wyżej licytujący nie mają pokrycia.
- Licytacja trwa określony czas, np. minutę od startu. Liczą się tylko oferty zatwierdzone przed jej zamknięciem.
- Przy ofertach o tej samej wartości stosujemy ustaloną regułę, np. pierwszeństwo oferty o mniejszym identyfikatorze. Daje ona ten sam wynik dla tego samego zbioru ofert, ale sama nie gwarantuje, że wszystkie procesy widzą te same dane.

Przykładowo gracz A z saldem 100 może ustawić limity 60, 70 i 80 dla trzech gier. Limity nie muszą sumować się do kwoty mniejszej od salda, ponieważ dopiero rzeczywiste oferty tworzą rezerwacje. Jeśli aktualna najwyższa oferta innego gracza wynosi 50, automat A może zaproponować 55, o ile pozwalają na to limit i środki dostępne po uwzględnieniu pozostałych rezerwacji.

### Wybór zwycięzcy i rozliczenie

Po zamknięciu system rozpatruje graczy według wartości ich najwyższych ofert. Jeśli najwyższy licytant nie ma pokrycia, sprawdza kolejnych. Jeżeli żaden kandydat nie spełnia warunków, gra kończy się bez zwycięzcy.

Wynik powinien zostać zapisany, a rezerwacje pozostałych graczy zwolnione. Rezerwacja zwycięzcy pozostaje do rozliczenia rzutu monetą. Broadcast informuje graczy o wyniku, ale nie jest źródłem prawdy o stanie środków.

Zwycięzca licytacji gra o kwotę swojej oferty. Przy stawce 55 wygrany rzut daje łącznie 110 punktów, czyli zwrot stawki i 55 zysku. Przegrany rzut oznacza utratę 55 punktów. Wynik rzutu i rozliczenie powinny być zapisane tak, aby ponowienie operacji nie powodowało kolejnego rzutu lub wypłaty.

### Co chcemy pokazać?

- **Przekroczenie salda:** dwa automaty gracza mogą jednocześnie odczytać 100 wolnych punktów i przyjąć oferty po 55 w różnych grach. Łączna rezerwacja wynosi wtedy 110.
- **Konkurujące oferty:** dwa automaty mogą odczytać tę samą najwyższą ofertę i jednocześnie zaproponować tę samą kolejną wartość.
- **Częściowy zapis:** awaria między zapisem oferty a aktualizacją rezerwacji może pozostawić ofertę bez pokrycia albo zablokowane punkty bez oferty.
- **Zamknięcie i rozliczenie:** oferta może zostać zapisana po zamknięciu gry, a ponowienie rozliczenia po awarii może spowodować podwójną wypłatę.
- **Niespójność replik:** przy słabszym poziomie spójności automat może odczytać nieaktualne saldo lub ofertę.

Wybór kolejnego kandydata jest próbą naprawy niespójności, a nie gwarancją poprawności. Dwie gry mogą jednocześnie sprawdzić to samo saldo i obie uznać, że wystarcza. Nawet `QUORUM` nie zamienia osobnych odczytów, sprawdzeń i zapisów w jedną operację atomową.

Testy powinny sprawdzać sumę rezerwacji, poprawność lidera i wyniku, termin przyjęcia oferty oraz jednokrotne rozliczenie. Porównamy `ONE` i `QUORUM`, używając kontrolowanych równoczesnych żądań i awarii. Część problemów wynika ze sposobu implementacji, a nie z błędu samej Cassandry.
