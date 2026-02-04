# pptx2md – Funkciók leírása

- PowerPoint `.pptx` fájlok tartalmának átalakítása **Markdown** formátumba.  
- A diák **címeinek és hierarchiájának felismerése**, akár egyéni címstruktúra alapján is.  
- **Szövegstílusok** megtartása: félkövér, dőlt, színes, hivatkozásos szövegek.  
- **Listák** és **többszintű felsorolások** pontos konvertálása.  
- **Táblázatok** kezelése, beleértve az összevont cellákat is.  
- **Képek kinyerése** a diákból és **relatív hivatkozásként** beillesztése a Markdownba.  
- **Többhasábos elrendezések felismerése** (opcionális, kísérleti).  
- **Prezenternóták** beillesztése a kimenetbe (vagy opcionálisan kihagyása).  
- **Diák határolása** `---` jellel, ha a cél Markdown-slideshow (pl. Quarto, Reveal.js).  
- **Szövegblokkok sorrendjének megőrzése**: felülről lefelé, balról jobbra.  
- **Alternatív kimeneti formátumok** támogatása:  
  - Markdown  
  - TiddlyWiki wikitext  
  - Madoko  
  - Quarto (`.qmd`)  
- **Részleges konverzió**: akár csak egy adott dia is feldolgozható.  
- **Címegyezés-kezelés**: hasonló címek felismerése és „(cont.)” toldat hozzáadása.  
- **Speciális karakterek** és **színek** kezelése HTML-címkékkel vagy azok elhagyása igény szerint.