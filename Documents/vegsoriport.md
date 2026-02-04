# Végső riport pptx2md 3. mérföldkő

## Formai elemek

| Szempont             | Leírás                                                                 |
|----------------------|------------------------------------------------------------------------|
| Egyedi azonosító     | PPTX2MD-TP-2025-001                                                    |
| Cím                  | Köztes riport pptx2md 3. mérföldkő      |
| Dátum                | 2025. december 7.                                                       |
| Készítők             | Huszár Attila, Korfanti Dániel Mihály, Pósa Levente, Tóth Benkő Balázs, Nagy Norman |
| Jóváhagyók           | Szatmári Attila                                                        |

---

## Vezetői összefoglaló 

A projekt harmadik fázisában a csapat elvégezte a pptx2md konverziós eszköz funkcionális tesztelését. A munkavégzés szervezetten, fennakadások nélkül zajlott, a csapat együttműködése megfelelő volt.

A harmadik fázisra meghatározott kilépési feltétel - "50 teszteset elkészült, lefutott, eredmények dokumentálva." - teljesült.

A funcionális tesztelés során 50 tesztesetből 19 sikeres (38%), 12 részleges (24%), 19 sikertelen (38%) eredményt ért el az eszköz. A tesztelés kimutatta, hogy az alkalmazás megbízhatóan kezeli az egyszerű szöveges és szerkezeti elemeket, ugyanakkor lényeges hiányosságok mutatkoznak a komplexebb tartalmak kezelésében.

A projekt során kisebb csúszások előfordultak, de ezek nem veszélyeztették a tesztelés teljesítését.

A teljes projekt során rendszeresen tartottunk online megbeszéléseket, amelyek segítették az előrehaladás nyomon követését. Ezeket az alkalmakat a [`meets.md`](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/blob/main/Documents/meets.md?ref_type=heads) fájlban dokumentáltuk.



## Tesztelési feladat bemutatása

<!-- Ide kell írni egy bemutatást. Légy kreatív, írhatja az AI, használd a teszttervet. -->
A projekt célja a pptx2md Python alkalmazás vizsgálata volt, amely PPTX prezentációkból generál MD (Markdown) formátumot. A tesztelési feladat három fő szakaszból áll: a tesztterv elkészítése, a statikus tesztelés és a funkcionális tesztelés.

A statikus tesztelés során a forráskódot automatizált eszközökkel (Pylint, Flake8) és kézi átvizsgálással elemeztük, hogy feltárjuk a szerkezeti, logikai vagy minőségi hibákat. Ezért 50 darab PPTX tesztesetet létesítettünk, amelyek különböző prezentáció elemeket  tartalmaznak. Tesztelés során megállapítottuk, hogy melyik bizonyos elemeket volt képes átalakítani MD formátumba.

A tesztelés után részleteztük a feltárt hibákat, a program működési korlátait és azokat, amelyek további fejlesztésekre szorulnak. A végső riport így átfogó képet ad a rendszer aktuális állapotáról és a fejlesztés lehetséges irányairól.

## Leszállítandók

| Fájlnév / dokumentum | Típus       | Rövid leírás |
|------------------------|-------------|----------------|
| [`functions.md`](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/blob/main/Documents/functions.md?ref_type=heads) | Dokumentáció | A program fő funkcióinak ismertetése. |
| [`Kritikus_hibak_dokumentalasa.md`](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/blob/main/Documents/kritikus_hibbak_dokumentalasa.md?ref_type=heads) | Hibajegyzék | A funkcionális hibák dokumentálása, előkészület a funkcionális teszthez |
| [`kulcsalghibak.md`](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/blob/main/Documents/kulcsalgahibak.md?ref_type=heads) | Dokumentáció | A kulcsfontosságú algoritmusok kézi átvizsgálásával azonosított lehetséges hibák összegzése |
| [`project_setup.md`](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/blob/main/Documents/project_setup.md?ref_type=heads) és [`project_setup_poetry.md`](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/blob/main/Documents/project_setup_poetry.md?ref_type=heads) | Dokumentáció | A program környezetének beállítása, függőségek telepítése és futtatási lépések, statikus teszt eszközök beállításával |
| [`Static_test_riport.md`](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/blob/main/Documents/Static_test_riport.md?ref_type=heads) | Riport      | A statikus elemző eszközök (Pylint, Flake8) futtatásának eredményei, a 10 legkritikusabb hiba leírásával |
| [`tool_results.txt`](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/blob/main/Documents/tool_results.txt?ref_type=heads) | Tesztkimenet | A Pylint és Flake8 eszközök teljes nyers kimenete, hibaüzenetekkel és figyelmeztetésekkel |
| [`Koztesriport.md`](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/blob/main/Documents/koztesriport.md?ref_type=heads) | Riport      | A projekt köztes állapotát összegző jelentés, eddigi eredményekkel és problémákkal |
| [`function_test_cases.md`](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/blob/main/Documents/function_test_cases.md?ref_type=heads) | Dokumentáció | A kiadott feladatunk listája |
| [`meets.md`](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/blob/main/Documents/meets.md?ref_type=heads) | Riport      | Projekt alatti köztes megbeszélések bizonyos tárgyakkal kapcsolatos riportja |
| [`Tests_1-10_riport.md`](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/blob/main/Ppts_for_testing/Tests_1-10/test_riport_1-10.md) | Tesztriport | 1-10 Teszteset riportja |
| [`Tests_11-20_riport.md`](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/blob/main/Ppts_for_testing/Tests_11-20/test_riport_11-20.md) | Tesztriport | 11-20 Teszteset riportja |
| [`Tests_21-30_riport.md`](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/blob/main/Ppts_for_testing/Tests_21-30/Tests_21-30_riport.md?ref_type=heads) | Tesztriport | 21-30 Teszteset riportja |
| [`Tests_31-40_riport.md`](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/blob/main/Ppts_for_testing/Tests_31-40/test_riport_31-40.md?ref_type=heads) | Tesztriport | 31-40 Teszteset riportja |
| [`Tests_41-50_riport.md`](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/blob/main/Ppts_for_testing/Tests_41_50/Tests_41-50_riport.md?ref_type=heads) | Tesztriport | 41-50 Teszteset riportja |
| [`function_test_riport.md`](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/blob/main/Documents/function_test_riport.md?ref_type=heads) | Riport | Az 50 teszteset összesített eredményeinek és statisztikáinak riportja |

## Elért eredmények


### Kód alapú tesztek eredményei

| Mérőszám | Érték / Megjegyzés |
|-----------|--------------------|
| Elemzett modulok száma | 6 (`main.py`, `entry.py`, `log.py`, `multi_column.py`, `outputter.py`, `parser.py`, `utils.py`) |
| Feltárt hibák (kulcsalgoritmusok kézi review) | 28 |
| Dokumentált kritikus hibák | 10 |
| Pylint összpontszám | **7.97 / 10** |
| Flake8 eredmény | Főbb hibák: sorhossz-túllépés, `bare except`, lambda hozzárendelés, whitespace és indentálási hibák |
| Leggyakoribb problémák | Túl általános kivételkezelés, hibás import, hiányzó kódolási megadás, lambda hozzárendelés |
| Fő kimenetek | Statikus tesztriport, hibadokumentáció, eszközök nyers kimenete |


A teljes kiértékelés a [Statikus tesztriportban](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/blob/main/Documents/Static_test_riport.md?ref_type=heads) olvasható.

### Nem kód alapú tesztek eredménynei

| Kategória | Darabszám | Százalék |
|-----------|-----------|----------|
| Sikeres (✔) | 18 | 36% |
| Részleges (⚠) | 8 | 16% |
| Sikertelen (✘) | 24 | 48% |

A funkcionális eredmények alapján az eszköz alkalmas alapvető, szövegközpontú PPTX fájlok konvertálására, de nem javasolt olyan területeken, ahol a vizuális tartalom vagy a strukturált adatok megőrzése kritikus.

#### Pozitívumok:

- Szöveges tartalom és Unicode/RTL elemek pontos konverziója.
- Speaker notes helyes feldolgozása.
- Nagy prezentációk kezelése.
- Egyszerű listák és táblázatok megfelelő működése.

#### Kritikus hiányosságok:

- Médiaelemek (videó, hang) teljes körű hiánya.
- Diagramok, SmartArt, képletek és alakzatok feldolgozatlanok.
- Linkkezelés problémás (mailto hiány, anchor text elvesztése, belső linkek megszűnése).
- Metaadatok, alt-text és review kommentek nem kerülnek át.
- Összetett táblázatoknál adatvesztés, formázási hibák.


A teljes kiértékelés a [Funkcionális tesztriportban](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/blob/main/Documents/function_test_riport.md?ref_type=heads) olvasható.


## Ráfordítás


| Csapattag | Story pontok (részfeladatok) | Tervezett | Összesen |
|------------|------------------------------|-----------|----------|
| Huszár Attila | 1 + 3 + 1 + 1 + 1 + 2 + 2 + 1            | 10         | 12        |
| Korfanti Dániel Mihály | 1 + 2 + 2 + 2 + 2                  | 9         | 9        |
| Pósa Levente | 1 + 1 + 1 + 1 + 2 + 2 + 2 + 2   | 10         | 12       |
| Tóth Benkő Balázs | 1 + 3 + 1 + 2 + 2                    | 9         | 9        |
| Nagy Norman | 3 + 2 + 2 + 2                      | 9         | 9        |


## Elvégzett feladatok 

### Mérföldkő 1: Tesztterv

| # | Feladat | Issue link | Készítette |
|---|----------|-------------|-------------|
| 1 | Ütemterv elkészítése | [#3](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/issues/3) | Huszár Attila |
| 2 | Tesztterv sablon elkészítése | [#4](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/issues/4) | Korfanti Dániel |
| 3 | Kockázat kezelés | [#10](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/issues/10) | Tóth Benkő |
| 4 | Tesztterv véglegesítése | [#8](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/issues/8) | Pósa Levente |

### Mérföldkő 2: Statikus tesztelés

| # | Feladat | Issue link | Készítette |
|---|----------|-------------|-------------|
| 5 | Projekt beüzemelése és dokumentálása | [#12](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/issues/12) | Tóth Benkő |
| 6 | Ütemterv frissítése<sup>*</sup> | [#16](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/issues/16) | Huszár Attila |
| 7 | Statikus tesztkörnyezet beüzemelése és dokumentálása | [#13](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/issues/13) | Pósa Levente |
| 8 | Funkciók feltárása és dokumentálása<sup>**</sup> | [#11](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/issues/11) | Huszár Attila |
| 9 | Kritikus funkcionális hibák dokumentálása<sup>***</sup> | [#14](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/issues/14) | Korfanti Dániel |
| 10 | Pylint riport elkészítése | [#19](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/issues/19) | Huszár Attila |
| 11 | Flake8 riport elkészítése | [#21](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/issues/21) | Pósa Levente |
| 12 | Kulcsalgoritmusok felülvizsgálata | [#18](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/issues/18) | Nagy Norman |
| 13 | Pylint és Flake8 riportok elemzése, súlyos hibák dokumentálása | [#20](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/issues/20) | Pósa Levente |
| 14 | Statikus teszt riport elkészítése | [#23](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/issues/23) | Pósa Levente |
| 15 | Köztes riport sablon elkészítése | [#25](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/issues/25) | Nagy Norman |
| 16 | Statikus teszt riport felülvizsgálata | [#24](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/issues/24) | Korfanti Dániel |
| 17 | Köztes riport ráfordítás | [#26](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/issues/26) | Tóth Benkő |
| 18 | Köztes riport validálása, adminisztráció | [#27](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/issues/27), [#9](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/issues/9), [#15](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/issues/15), [#22](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/issues/22)  | Huszár Attila |

### Mérföldkő 3: Funkcionális tesztelés

| # | Feladat | Issue link | Készítette |
|---|----------|-------------|-------------|
| 19 | Funkcionális tesztesetek összegyűjtése | [#29](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/issues/29) | Huszár Attila |
| 20 | Első 10 teszteset elkészítése és kiértékelése | [#30](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/issues/30) | Huszár Attila |
| 21 | Második 10 teszteset elkészítése és kiértékelése | [#31](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/issues/31) | Korfanti Dániel Mihály |
| 22 | Harmadik 10 teszteset elkészítése és kiértékelése | [#32](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/issues/32) | Pósa Levente |
| 23 | Negyedik 10 teszteset elkészítése és kiértékelése | [#36](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/issues/36) | Tóth Benkő Balázs |
| 24 | Ötödik 10 teszteset elkészítése és kiértékelése | [#34](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/issues/34) | Nagy Norman |
| 25 | Funkcionális tesztriport elkészítése | [#33](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/issues/33) | Tóth Benkő Balázs |
| 26 | Funkcionális tesztek eredményeinek dokumentálása | [#35](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/issues/35) | Pósa Levente |
| 27 | Statikus és funkcionális tesztriport ellenőrzése, struktúrális hibák javítása | [#37](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/issues/37) | Korfanti Dániel Mihály |
| 28 | Végső riport sablon elkészítése | [#38](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/issues/38) | Huszár Attila |