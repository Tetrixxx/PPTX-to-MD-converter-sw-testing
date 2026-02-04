A címekhez (TITLE) nem mindig megfelelően jelenik meg a markdown szintaxis. A TITLE szöveg csak szimpla szövegként, nem pedig szabványos markdown címsorként jelenik meg.

Listák esetén (számozott és felsorolásos listák) a markdown szerkezet rendben van, viszont a bekezdések között a konverzió során eltűnhetnek a sortörések, ami miatt olvashatósági problémák léphetnek fel.

Táblázatok nem jelennek meg szabályosan markdown táblázatként, inkább felsorolt cellák formájában, ami nem felel meg a markdown táblázatos megjelenítés igényeinek.

Szövegformázások (félkövér, dőlt, aláhúzott) nem jelennek meg helyesen, illetve egyes speciális elemek, például hivatkozások a span stílusokat is tartalmazzák markdownként, ami nem megfelelő.

Kódblokkok nem kapnak megfelelő markdown jelölést (```), hanem sima sorokként szerepelnek.

Megjegyzések jegyzetként ("--- Ez egy jegyzet, amit a konverternek is fel kellene ismernie.") nem jelennek meg megfelelően a markdown formátumban, hiányoznak a megfelelő jegyzet formázások.

Egyes képek és elrendezési elemek esetén csak sima szöveg kerül a markdown fájlba, amelyek nem adják vissza az eredeti PPTX vizuális struktúráját.

Háttérszínek, háttérminták és egyéb formázások nem jelennek meg egyáltalán, mert markdown alapból ezek támogatása limitált.