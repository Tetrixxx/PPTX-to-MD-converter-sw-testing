# Funkcionális Tesztriport - pptx2md

## Formai elemek

| Szempont             | Leírás                                                       |
|----------------------|--------------------------------------------------------------|
| **Egyedi azonosító** | PPTX2MD-FTR-2025-001                                         |
| **Cím** | Funkcionális teszt riport a pptx2md-vel futtatott tesztekről |
| **Dátum** | 2025. december 7.                                            |
| **Készítők** | Tóth Benkő Balázs                                            |
| **Jóváhagyók** | Korfanti Dániel Mihály                                       |

## 1. Statisztika

*A lenti lista alapján újraszámolva.*

| Kategória | Darabszám | Százalék |
|-----------|:---------:|:--------:|
| **Sikeres (✔)** | **19** | **38%** |
| **Részleges (⚠)** | **12** | **24%** |
| **Sikertelen (✘)** | **19** | **38%** |
| **Összesen** | **50** | **100%** |

## 2. Részletes Tesztlista

| # | Teszt neve | Státusz | Megjegyzés / Hiányosság |
|---|------------|:-------:|-------------------------|
| 1 | Egyszerű egydiás cím | ✔ | Sikeres konverzió |
| 2 | Cím + alcím | ⚠ | Második cím sima címként jelenik meg, nem H2 |
| 3 | Egyszavas címsor és törzsszöveg | ✔ | Sikeres konverzió |
| 4 | Felsorolás (egyszintű, bullet) | ✔ | Sikeres konverzió |
| 5 | Sorszámozott lista (egyszintű) | ⚠ | Szöveg kinyerve, de nem számozott listaként (csak sima szöveg) |
| 6 | Beágyazott (hierarchikus) lista | ✔ | Sikeres konverzió |
| 7 | Különböző listajelek egy dián | ⚠ | Szöveg kinyerve, de listajel formázás elveszett |
| 8 | Formázott szöveg | ⚠ | Félkövér, dőlt működik, áthúzott nem |
| 9 | Különböző betűméretek | ⚠ | Szöveg kinyerve, de a méretből adódó hierarchia (H2/H3) elveszett |
| 10 | Több textbox egy dián | ✔ | Sikeres konverzió |
| 11 | Kép alt-texttel | ✘ | Alt text nem került át a markdownba |
| 12 | Kép alt nélkül | ✘ | Kép megjelenik, de nincs figyelmeztetés az alt text hiányáról |
| 13 | Több kép egy dián | ✔ | 4 kép külön sorokban helyesen megjelenik |
| 14 | Egyszerű táblázat | ✔ | Normál Markdown táblázat helyesen konvertálva |
| 15 | Merged cellás táblázat | ✘ | Táblázat üres cellával jelenik meg, összevonási információ elveszett |
| 16 | Diagram / chart | ✘ | Diagram egyáltalán nem került kinyerésre (sem kép, sem adat) |
| 17 | SmartArt | ✘ | Szöveges tartalom sem jelent meg listaként |
| 18 | Beágyazott Excel (OLE) | ✘ | Táblázat nem került kinyerésre, figyelmeztető komment hiányzik |
| 19 | Külső link | ⚠ | Link működik, de az URL-t használja link szövegként (anchor text elveszett) |
| 20 | Email link | ✘ | Mailto link egyáltalán nem jelent meg a kimenetben |
| 21 | Belső link | ⚠ | Link funkció elveszett, csak a sima szöveg került át |
| 22 | Speaker notes | ✔ | Jegyzetek átkonvertálva, láthatóak MD-ben |
| 23 | Csak jegyzet (üres slide) | ✔ | MD jelzi az üres slide-ot |
| 24 | Animációk | ✔ | Animációk figyelmen kívül hagyva (Markdownban helyes működés) |
| 25 | Rejtett slide | ⚠ | A "Rejtett" jelölést figyelmen kívül hagyta, a tartalom megjelent a kimenetben |
| 26 | Slide master / placeholder | ✔ | Master placeholder szövege átkerült |
| 27 | Footer, date | ✔ | Footer és dátum sor megjelenik MD-ben |
| 28 | Átfedő textboxok | ✔ | Mindkét textbox külön bekezdésként |
| 29 | Szöveg képen | ✔ | Szöveg külön sorban, kép placeholder-rel |
| 30 | SVG / vektor | ✔ | SVG tartalom szövegesen jelölve |
| 31 | Videó beágyazás (MP4) | ✘ | Nincs kimenet, videó figyelmen kívül marad |
| 32 | Hang beágyazás (MP3) | ✘ | Képként jelenik meg, nem audio jelölésként |
| 33 | Unicode és emoji karakterek | ✔ | Összes karakter helyesen megőrzött |
| 34 | RTL (jobbról-balra) szöveg | ✔ | RTL szöveg helyesen megőrzött |
| 35 | Matematikai képlet | ✘ | Nincs kimenet, képlet figyelmen kívül marad |
| 36 | Kódrészlet (monospace font) | ⚠ | Szöveg átkerült, de nincs kódblokk formázás |
| 37 | Többnyelvű szöveg | ✔ | Mindkét bekezdés helyesen átkerült |
| 38 | Alakzat szöveggel | ✘ | Nincs kimenet, alakzat szöveg nem kerül kiolvasásra |
| 39 | Cím nélküli dia | ⚠ | Alcím címként jelenik meg, nincs automatikus "Slide N" jelölés |
| 40 | Duplikált diák | ⚠ | Tartalom átkerült, de a formázás inkonzisztens a két dia között |
| 41 | Review comments | ✘ | Nem írta át MD-be a megjegyzéseket |
| 42 | Protected content | ✘ | Jelszóvédett rész nem olvasható |
| 43 | Notes + author meta | ✘ | Nem írt ki semmit |
| 44 | Képaláírás | ⚠ | Szöveg megjelenik, de hiányzik a szemantikai összekapcsolás a képpel |
| 45 | Checkbox lista | ✘ | Figyelmen kívül hagyta a checkboxokat |
| 46 | Háttérkép | ✘ | Nem érzékelte a képet a háttérben |
| 47 | Metaadatok | ✘ | Nem érzékelte a metaadatokat (Author, Created) |
| 48 | Betűszínek | ✘ | Kevés színt állapított meg, nincsenek megfelelően tagolva |
| 49 | Grouped objects | ✘ | Szövegdoboz érzékelve, csoportosított ikonok nem |
| 50 | Nagy prezentáció | ✔ | Hibamentesen konvertálta a 200 diás PPT-t |

## 3. Főbb Megállapítások

### Működő funkciók
- Alapvető szöveges tartalom kinyerése
- Unicode és RTL szövegek kezelése
- Speaker notes konverzió
- Nagy méretű prezentációk feldolgozása
- Alapvető lista formázás (bullet listák)
- Egyszerű táblázatok konverziója

### Kritikus hiányosságok
- **Média:** Videó és audio tartalom felismerése hiányzik.
- **Objektumok:** Matematikai képletek, SmartArt, alakzatok szövege és diagramok (chart) teljesen elvesznek.
- **Linkek:** Belső linkek és Email (mailto) linkek nem működnek, külső linkeknél az anchor text vész el.
- **Metaadatok:** Szerzői adatok, review commentek és kép alt-text információk hiánya.
- **Táblázatok:** Összevont (merged) cellák esetén adatvesztés vagy formázási hiba.

### Részleges működés
- Sorszámozott listák (csak szöveg, számozás nélkül)
- Rejtett diák (technikailag működik a konverzió, de a rejtett státuszt figyelmen kívül hagyja)
- Formázott szöveg (félkövér/dőlt OK, áthúzott/kódblokk nem)
- Heading hierarchia (H2 felismerése bizonytalan)

## 4. Összegzés és Ajánlás

Az eszköz **alkalmas** egyszerű, szöveg-fókuszú prezentációk archiválására, gyors jegyzetkészítésre, valamint nagy mennyiségű PPTX fájl kereshetővé tételére (szövegbányászat).

**NEM ajánlott** a használata, amennyiben:
- A prezentáció vizuális információt hordoz (diagramok, folyamatábrák, SmartArt).
- A dokumentum matematikai vagy tudományos képleteket tartalmaz.
- Az akadálymentesség (Alt-text) megőrzése kritikus szempont.
- A hivatkozások (linkek) pontos működése elengedhetetlen.