Liczba graczy:
- od 2 do N (dowolnie) (powiedzmy 4)

Na początku ustawiamy ile punktów każdy gracz ma do przeznaczenia na swoją drużynę
Każdy statek ma swój koszt w punktach, gracz dowolnie dobiera statki, których łączny koszt jest mniejszy niż limit punktów.

Cel gry: zniszczenie wszystkich statków przeciwnika

Plansza: ograniczona, o kształcie koła - albo ściana, albo promieniowanie które stopniowo uszkadza statki, które wylecą poza promień
+ Albo battle royale (zmniejsza się promień) - raczej nie
+ Albo w dużym kole jest mniejsze koło, wewnątrz którego muszą być wszystkie statki (poza nim dostają obrażenia) - małe koło porusza się bardzo powoli, raz na jakiś czas zmienia kierunek

Jeśli żaden statek nie został zniszczony przez X czasu - remis


## Statki
Wykrywanie statków
- pole widzenia (pasywne) - niekoniecznie okrągłe, raczej nie
- sonar (aktywny - umiejętność) - dwustronny: jeśli mój statek wykrył sonarem statek przeciwnika, przeciwnik również wie o moim statku
- nasłuchiwanie - każdy moduł nasłuchu może wykryć statek przeciwnika w swoim zasięgu (polu słyszalności) - najbliższy moduł nasłuchu zgłasza wykrycie (nie jego pozycję, tylko true/false)


Poruszanie, obracanie oraz strzelanie ze statku wydaje dźwięk, który może zostać wykryty przez moduły nasłuchu przeciwnika.


Interfejs statku (wyświetlany np. w rogu albo na dole ekranu):
- tryb poruszania: statyczny (rozkaz ruchu powoduje tylko obrót), wolny, średni, szybki
- umiejętności, ataki


Umiejętności statków:
- broń (różne rodzaje) - ma cool-up: po wydaniu rozkazu strzału w jakimś kierunku musimy poczekać parę sekund zanim strzał zostanie faktycznie oddany
- tarcze - włączają się na chwilę i same wyłączają
- sonary
- "miny" dźwiękowe - zostawiasz je za sobą, udaje statek - obrócone w stronę w którą leciałeś w momencie zostawienia
- teleport - długi cooldown, natychmiast przenosi statek gdzie indziej w jakimś ograniczonym zasięgu


Powiadomienia:
- za każdym razem kiedy coś istotnego się stanie (usłyszymy inny statek, zobaczymy coś, zostaniemy zaatakowani, stracimy statek, zniszczymy przeciwnika):
- odpowiedni symbol i kolor na minimapie
- dźwięk (dźwięki kolejkowane, żeby nie odtworzyły się dwa w tym samym momencie)
