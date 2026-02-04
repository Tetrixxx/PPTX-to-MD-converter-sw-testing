<ins>__main__.py</ins>
- --image-width default érték hiánya (opcionális, de nem fogadhatja el None-t)
- argumentum „enable-slides”  - elírás a help szövegben 
  - deliniate helyett delineate
- args.output.parent létezése nincs garantálva
- --title fájl megadáskor a kód nem fogja ellenőrizni, hogy ez létezik
- --disable-wmf flag paraméter nincs is használva
  - több formátum flag egyidejű engedélyezése zavaros lesz, mert csak az utolsó feltétel érvényesül

<ins>entry.py</ins>
- config.title_path nincs validálva a létezése
  - ha nem létezik az útvonal, akkor prepare_titles() FileNotFoundError-t dob
-	törékeny a JSON output ellenőrzése (nem határozza meg megfelelően az útvonalat)
  - nincs megadva az enkódolás, mikor JSON-ben írja meg (non-ASCII karakterek fordulhatnak elő)
- kimeneti könyvtár hiánya esetén az outputter FileNotFoundError-t dob kimeneti fájl megírásakor
- parse()-nál nincs hibakezelés

<ins>log.py</ins>
- tqdm.write() deadlock veszély
 - sys.stdout-ot használ, és újabb log eseményt válthat ki, ami újra belép az emit()-be -> reentrancia probléma
 - root_logger globális törlése problémás lehet library környezetben
  - minden korábbi logoló komponenset töröl
- compat_tqdm=True alapértelmezett viselkedés
  - na tqdm nincs telepítve, ImportError lesz
- nem kezeli a stderr irányt
  - legtöbb logging framework stderr-re ír, nem pedig stdout-ra
- formatter fix INFO szinten – nincs DEBUG támogatás
  - minden debug logot kiszűri, de a –verbose flaget nem lehet aktiválni

<ins>multi_column.py</ins>
- gauss függvényekben, ha esetleg a szigma 0 lenne, akkor végtelen ciklusba kerülne (41-51)
- fit_column_model() numerikus és logikai hibák (64)
  - mi lenne akkor, ha q2==q1 vagy q2 – q1 < 0 lenne?
- compute_pdf_overlap() np.sum(intersection)-ben nem veszi figyelembe a x lépésközt (57)
- ungroup_shapes() rekurzív feldolgozási hiba, ha egy shape hibás, akkor az egész fa  feldolgozása torzulhat (110)
- is_two_column_text() – hibás feltétel és visszatérési típus (123)
  - A függvény kétféle típusú értéket ad vissza: (list, list) vagy False.
- assign_shapes() shape-eloszlás logikában hibás a raise használata (146)
- get_multi_column_slide_if_present() – logikai hibák (210)
  - pptx.util.Length(prs.slide_with) egy objektum, nem float
  - np.arange(1, slide_width_mm) hiba, mert Length nem numerikus

<ins>outputter.py</ins>
- fájlkezelés open() és os.makedirs()   __init__  (28-31)
  - ha config.output_path nem Path objektum, akkor a .parent hibát okoz (AttributeError)
  - ha nincs írási jogosultság, open() dob PermissionError-t
- output()
  - match case használat Python 3.10 vagy annál régebbi verziók szintaktikai hibát dob (49-71)
  - last_element logika a listákhoz (46)
  - ha az utolsó elem nem ListItem, de nincs listairányítás (put_list_header()), előfordulhat, hogy listazárás nélkül marad
- get_formatted_runs() stílus és hyperlink (109-116)
  - ha run.style None, akkor AttributeError-t kapunk
  - az elif miatt accent és strong egyszerre nem alkalmazható
- put_table() táblázat sorok és cellák  (177-181)
  - ha row tartalmaz None értéket, akkor a replace() függvény dob AttributeError-t
  - üres tábla esetén table[0] IndexError
- put_image() URL encoding (171-175, 219-223, 262-270, 393-397)
  - ha a path nem string (pl. Path), akkor TypeError-t kapunk
  - az urllib.parse.quote() nem kezeli automatikusan a windowsos backslash ’\’ karaktereket
- Escaping és regex  (159-160)
  - get_escaped() minden HTML-t és Markdown szintaxist escape-el, ami összezavarhatja a beágyazott HTML markup-ot (get_colored és get_hyperlink után)
  - Regex „<[>]+>” túl általános -> HTML attribútumokat is széttröheti
- QuartoFormatter – multi-column logika (341-348)
  - 0 vagy 1 oszlopnál ValueError dobódik, de nincs fallback
  - Slide-osztályban nem ellenőrzik, hogy minden column egy lista
  - többször hívjuk meg a close() függvényt
- Ha a Formatter.close() többször hívódik (pl. exception után), „ValueError: I/O operation on close file” fordulhat elő

<ins>parser.py</ins>
- process_picture()
  - ha output_path és image_dir külön meghajtón lenne, akkor ValueError-t dobna (160)
  - A .ext tulajdonság nem mindig ad kisbetűs kiterjesztést pl. JPG -> jpg (155-159)
- get_text_runs()
  - ha run.font.color nincs definiálva, akkor AttributeError-t keletkezhet (110)
- process_table()
  - ha egy cella üres, cell.text_frame nem biztos, hogy elérhető legyen -> AttributeError (188-190)
- is_accent(), is_strong() függvények azok redundánsak (78-85)

<ins>utils.py</ins>
- prepare_titles() (86-87)
  - ha üres lenne a vonal, vagy csak szóközöket tartalmaz, akkor Index error-t ad a ciklus
- fix_null_rels() 
  - fájlkezelője nem használja a kontextus kezelőket (39-47)
  - rossz zip-et produkálna Windows-on (49-50)
  - ez a kód túlságosan összetett (37)
- load_pptx() exception kezelés túl tágas (61-77)
  - figyelmen kívül hagyja a lehetséges exceptionokat (pl. PackageNotFoundError, BadZipFile, stb.), melyeket a python-pptx tudja kezelni a hibákat.
- rgb_to_hex()
  - ha rgb a pptx.dml.color.RGBColor részese, akkor ez iterálható, de nem mindig egy tuple, néha ez egy bytes objektum (99-101)
