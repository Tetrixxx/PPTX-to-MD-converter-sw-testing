1. Egyszerű egydiás cím

   * **PPT:** egy slide, nagy cím: „Projekt bemutató”
   * **Elvárt MD:** # Projekt bemutató (egyetlen H1, semmi extra)

2. Cím + alcím

   * **PPT:** cím „Napirend”, alcím „Q4 célok”
   * **Elvárt MD:** # Napirend, alatta ## Q4 célok

3. Egyszavas címsor és törzsszöveg

   * **PPT:** cím + paragrafusnyi törzs (2 mondat)
   * **Elvárt MD:** H1 cím + bekezdés, sortörések megőrizve

4. Felsorolás (egyszintű, bullet)

   * **PPT:** 4 bullet pont
   * **Elvárt MD:** egyszerű lista, eredeti sorrendben

5. Sorszámozott lista (egyszintű)

   * **PPT:** 3 számozott pont
   * **Elvárt MD:** 1., 2., 3. lista

6. Beágyazott (hierarchikus) lista

   * **PPT:** 1 főpont + 2 al-bullet
   * **Elvárt MD:** megfelelő indentált Markdown lista

7. Különböző listajelek egy dián

   * **PPT:** vegyes bullet + számozott
   * **Elvárt MD:** külön listákra bontva, logikai sorrendben

8. Formázott szöveg

   * **PPT:** félkövér, dőlt, áthúzott
   * **Elvárt MD:** **…**, *…*, ~~…~~

9. Különböző betűméretek

   * **PPT:** 44pt cím, 18pt alcím, 12pt törzs
   * **Elvárt MD:** csak H1/H2/p szerepkör, méret nélkül

10. Több textbox egy dián

    * **PPT:** 2 külön szövegdoboz
    * **Elvárt MD:** két külön bekezdés, sorrend megőrizve

11. Kép alt-texttel

    * **PPT:** alt: „Így néz ki”
    * **Elvárt MD:** ![Így néz ki](image1.png)

12. Kép alt nélkül

    * **PPT:** alt hiányzik
    * **Elvárt MD:** ![](image1.png) + <!-- image had no alt text -->

13. Több kép egy dián

    * **PPT:** 4 kép
    * **Elvárt MD:** négy külön sorba tett hivatkozás

14. Egyszerű táblázat (nem merged)

    * **PPT:** 3×3 fejléc
    * **Elvárt MD:** normál Markdown táblázat

15. Merged cellás táblázat

    * **PPT:** összevont header
    * **Elvárt MD:** MD táblázat + <!-- colspan:2 -->

16. Diagram / chart

    * **PPT:** oszlopdiagram
    * **Elvárt MD:** adatokat táblázatban + <!-- chart: column chart exported as table -->

17. SmartArt

    * **PPT:** szervezeti ábra
    * **Elvárt MD:** hierarchikus lista vagy <!-- SmartArt not converted -->

18. Beágyazott Excel (OLE)

    * **PPT:** Excel sheet
    * **Elvárt MD:** táblázat, ha nem kinyerhető: <!-- embedded Excel object omitted -->

19. Külső link

    * **PPT:** URL [https://openai.com](https://openai.com)
    * **Elvárt MD:** [OpenAI](https://openai.com)

20. Email link

    * **PPT:** mailto
    * **Elvárt MD:** [contact@cég.hu](mailto:contact@cég.hu)

21. Belső link

    * **PPT:** Slide 5-re mutat
    * **Elvárt MD:** Belső linket figyelmen kívül hagyja

22. Speaker notes

    * **PPT:** slide + 2 mondat jegyzet
    * **Elvárt MD:** > átkovertálja a jegyzeteket

23. Csak jegyzet (üres slide)

    * **PPT:** nincs tartalom
    * **Elvárt MD:** jelzés üres slide-ról

24. Animációk

    * **PPT:** beúszás
    * **Elvárt MD:** animációk elhagyva

25. Rejtett slide

    * **PPT:** hidden slide
    * **Elvárt MD:** Ignorálja a taget -> átkonvertálja a diát

26. Slide master / placeholder

    * **PPT:** masterből jön tartalom
    * **Elvárt MD:** konkrét tartalom

27. Footer, date

    * **PPT:** © 2025 Cég, dátum
    * **Elvárt MD:** footer sor

28. Átfedő textboxok

    * **PPT:** overlay
    * **Elvárt MD:** külön bekezdések

29. Szöveg képen

    * **PPT:** overlay
    * **Elvárt MD:** szöveg külön + kép, megjegyzéssel

30. SVG / vektor

    * **PPT:** SVG
    * **Elvárt MD:** kép

31. Videó

    * **PPT:** MP4
    * **Elvárt MD:** <!-- video omitted --> + opcionális thumbnail

32. Audio

    * **PPT:** mp3
    * **Elvárt MD:** <!-- audio omitted -->

33. Unicode, emoji

    * **PPT:** ékezet + 😊
    * **Elvárt MD:** UTF-8 megtartva

34. RTL szöveg

    * **PPT:** arab / héber
    * **Elvárt MD:** megőrzött szöveg + <!-- RTL text preserved -->

35. Matematikai képlet

    * **PPT:** Equation
    * **Elvárt MD:** $$ … $$ vagy <!-- equation omitted -->

36. Monospace / kód

    * **PPT:** kódrészlet
    * **Elvárt MD:** kódblokk

37. Többnyelvű

    * **PPT:** magyar + angol
    * **Elvárt MD:** két bekezdés + opcionális <!-- lang -->

38. Shape-ben szöveg

    * **PPT:** kör + „OK”
    * **Elvárt MD:** egyszerű szöveg + <!-- from shape -->

39. Slide cím nélkül

    * **PPT:** nincs title
    * **Elvárt MD:** automatikus cím: ## Slide N

40. Duplicate slides

    * **PPT:** két azonos slide
    * **Elvárt MD:** mindkettő szerepel

41. Review comments

    * **PPT:** szerkesztői megjegyzés
    * **Elvárt MD:** <!-- comment by User: … -->

42. Protected content

    * **PPT:** jelszóvédett rész
    * **Elvárt MD:** <!-- content protected, cannot extract -->

43. Notes + author meta

    * **PPT:** jegyzet szerzővel
    * **Elvárt MD:** **Notes (Author: …):** + blockquote

44. Képaláírás

    * **PPT:** caption
    * **Elvárt MD:** *Caption: …*

45. Checkbox lista

    * **PPT:** check ikonok
    * **Elvárt MD:** - [x] / - [ ] ha felismerhető

46. Háttérkép

    * **PPT:** full-slide background
    * **Elvárt MD:** szöveg + <!-- background image -->

47. Metaadatok

    * **PPT:** Author + Created
    * **Elvárt MD:** dokumentum tetején meta komment

48. Betűszínek

    * **PPT:** színezett szavak
    * **Elvárt MD:** sima szöveg + <!-- color removed -->

49. Grouped objects

    * **PPT:** csoportosított ikon+szöveg
    * **Elvárt MD:** szövegek sorban + <!-- grouped objects ungrouped -->

50. Nagy prezentáció

    * **PPT:** 200 slide
    * **Elvárt MD:** teljes MD export + <!-- processed 200 slides in single run -->
