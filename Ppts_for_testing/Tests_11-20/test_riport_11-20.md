# Funkcionális tesztek 11-20 (Kiértékelés)

## 11. Kép alt-texttel
- **PPT:** Kép alt texttel ("Így néz ki").
- **Elvárt MD:** `![Így néz ki](image1.png)`
- **Eredmény:** `![](img...png)`
- **Megállapítás:** **Sikertelen**. A konverter nem emelte át az alt textet a markdownba.

## 12. Kép alt nélkül
- **PPT:** Kép alt text nélkül.
- **Elvárt MD:** `![](image1.png) + <!-- image had no alt text -->`
- **Eredmény:** `![](img...png)` (komment nélkül)
- **Megállapítás:** **Sikertelen**. A kép megjelenik, de a rendszer nem jelzi kommentben az alt text hiányát.

## 13. Több kép egy dián
- **PPT:** 4 kép egy dián.
- **Elvárt MD:** Négy külön sorba tett hivatkozás.
- **Eredmény:** 4 db kép hivatkozás (`![](...)`) külön sorokban.
- **Megállapítás:** **Sikeres**.

## 14. Egyszerű táblázat (nem merged)
- **PPT:** 3x3 táblázat.
- **Elvárt MD:** Normál Markdown táblázat.
- **Eredmény:** Helyes Markdown táblázat struktúra.
- **Megállapítás:** **Sikeres**.

## 15. Merged cellás táblázat
- **PPT:** Összevont fejléc (colspan).
- **Elvárt MD:** MD táblázat + `<!-- colspan:2 -->`
- **Eredmény:** MD táblázat üres cellával az összevonás helyén, komment nélkül.
- **Megállapítás:** **Sikertelen**. A táblázat megjelenik, de az összevonásra vonatkozó információ vagy szemantikai jelzés elveszett.

## 16. Diagram / chart
- **PPT:** Oszlopdiagram.
- **Elvárt MD:** Adatok táblázatban + `<!-- chart: column chart exported as table -->`
- **Eredmény:** Üres kimenet (csak a cím).
- **Megállapítás:** **Sikertelen**. A diagramot egyáltalán nem sikerült kinyerni (sem képként, sem adatként).

## 17. SmartArt
- **PPT:** Szervezeti ábra (alakzatokból emulálva).
- **Elvárt MD:** Hierarchikus lista vagy `<!-- SmartArt not converted -->`
- **Eredmény:** Üres kimenet (csak a cím).
- **Megállapítás:** **Sikertelen**. A szöveges tartalom sem jelent meg listaként.

## 18. Beágyazott Excel (OLE)
- **PPT:** Excel emuláció (Táblázat + Szöveg).
- **Elvárt MD:** Táblázat vagy `<!-- embedded Excel object omitted -->`
- **Eredmény:** Csak a kísérő szövegdoboz jelent meg, a táblázat nem.
- **Megállapítás:** **Sikertelen**. A táblázat nem került kinyerésre, és hiányzik a figyelmeztető komment is.

## 19. Külső link
- **PPT:** URL link.
- **Elvárt MD:** `[OpenAI](https://openai.com)`
- **Eredmény:** `[https://openai\.com](https://openai.com)` (A megjelenő szöveg a PPT-ben az URL volt).
- **Megállapítás:** **Részben sikeres**. A link létrejött, de a konverter a megjelenő szöveget használja link szövegként (ami elvárható működés), viszont nem alakította át olvashatóbb formára (pl. "OpenAI"), hacsak az eredetiben nem az volt.

## 20. Email link
- **PPT:** Mailto link.
- **Elvárt MD:** `[contact@cég.hu](mailto:contact@cég.hu)`
- **Eredmény:** Üres kimenet (a linket tartalmazó szövegdoboz nem jelent meg).
- **Megállapítás:** **Sikertelen**. A "kapcsolat" szövegű linket tartalmazó elem nem került a kimenetbe.
