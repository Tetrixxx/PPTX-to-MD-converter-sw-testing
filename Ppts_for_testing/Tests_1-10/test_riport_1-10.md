# Funkcionális tesztek 1-10

## Egyszerű egydiás cím
- **PPT:** egy slide, nagy cím: „Projekt bemutató”
- **Elvárt MD:** # Projekt bemutató (egyetlen H1, semmi extra)
- **Megállapítás:** Sikeres

---

## Cím + alcím
- **PPT:** cím „Napirend”, alcím „Q4 célok”
- **Elvárt MD:** # Napirend, alatta ## Q4 célok
- **Megállapítás:** Félsiker, szöveg kinyerve, de a második cím sima címként jelenik meg

---

## Egyszavas címsor és törzsszöveg
- **PPT:** cím + paragrafusnyi törzs (2 mondat)
- **Elvárt MD:** H1 cím + bekezdés, sortörések megőrizve
- **Megállapítás:** Sikeres

---

## Felsorolás (egyszintű, bullet)
- **PPT:** 4 bullet pont
- **Elvárt MD:** egyszerű lista, eredeti sorrendben
- **Megállapítás:** Sikeres

---

## Sorszámozott lista (egyszintű)
- **PPT:** 3 számozott pont
- **Elvárt MD:** 1., 2., 3. lista
- **Megállapítás:** Félsiker, szöveg kinyerve, de nem számozott listaként jelenik meg.

---

## Beágyazott (hierarchikus) lista
- **PPT:** 1 főpont + 2 al-bullet
- **Elvárt MD:** megfelelő indentált Markdown lista
- **Megállapítás:** Sikeres

---

## Különböző listajelek egy dián
- **PPT:** vegyes bullet + számozott
- **Elvárt MD:** külön listákra bontva, logikai sorrendben
- **Megállapítás:** Félsiker, szöveg kinyerve, de nem számozott listaként jelenik meg.

---

## Formázott szöveg
- **PPT:** félkövér, dőlt, áthúzott
- **Elvárt MD:** **…**, *…*, ~~…~~
- **Megállapítás:** Félsiker, szöveg kinyerve, félkövér, dőlt formázva, áthúzott nem.

---

## Különböző betűméretek
- **PPT:** 44pt cím, 18pt alcím, 12pt törzs
- **Elvárt MD:** csak H1/H2/p szerepkör, méret nélkül
- **Megállapítás:** Félsiker, szöveg kinyerve, H2 szerepkör nem működik.

---

## Több textbox egy dián
- **PPT:** 2 külön szövegdoboz
- **Elvárt MD:** két külön bekezdés, sorrend megőrizve
- **Megállapítás:** Sikeres

---



