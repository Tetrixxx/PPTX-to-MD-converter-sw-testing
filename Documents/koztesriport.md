# Köztes riport pptx2md 2. mérföldkő

## Formai elemek

| Szempont             | Leírás                                                                 |
|----------------------|------------------------------------------------------------------------|
| Egyedi azonosító     | PPTX2MD-TP-2025-001                                                    |
| Cím                  | Köztes riport pptx2md 2. mérföldkő      |
| Dátum                | 2025. november 10.                                                       |
| Készítők             | Huszár Attila, Korfanti Dániel Mihály, Pósa Levente, Tóth Benkő Balázs, Nagy Norman |
| Jóváhagyók           | Szatmári Attila                                                        |

---

## Vezetői összefoglaló

A második mérföldkő során a csapat sikeresen végrehajtotta a statikus teszteléshez kapcsolódó feladatokat, és elkészítette a szükséges dokumentációkat és riportokat. A projektkörnyezet beüzemelése, a Pylint és Flake8 eszközök futtatása, valamint az eredmények kiértékelése megtörtént. A teszttervben meghatározott kilépési feltételt – „Riport elkészült, hibák dokumentálva, 10 kritikus hiba feltárva” – a csapat teljesítette.

A csapat ezen felül előkészült a funkcionális tesztelési szakaszra is: a program funkciói feltárásra és dokumentálásra kerültek, illetve azonosítottunk potenciális hibákat a funkcionalitásban is.

A mérföldkő során rendszeresen tartottunk online megbeszéléseket, amelyek segítették az előrehaladás nyomon követését. Ezeket az alkalmakat a [`meets.md`](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/blob/main/Documents/meets.md?ref_type=heads) fájlban dokumentáltuk.

A munkavégzés során két feladatban fordult elő kisebb csúszás, főként a ZH-időszak és szakdolgozati teendők miatti túlterheltség, valamint egy rövid betegség következtében, de ezek nem veszélyeztették a mérföldkő teljesítését.

Összességében a csapat a kitűzött célokat határidőre teljesítette: a statikus tesztelés lezárult, a hibák dokumentálva vannak, és a projekt készen áll a funkcionális tesztelési fázis megkezdésére.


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


## Elért eredmények

### Fájlok és dokumentumok

| Fájlnév / dokumentum | Típus | Rövid leírás |
|------------------------|--------|----------------|
| [`functions.md`](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/blob/main/Documents/functions.md?ref_type=heads) | Dokumentáció | A program fő funkcióinak ismertetése. |
| [`Kritikus_hibak_dokumentalasa.md`](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/blob/main/Documents/kritikus_hibbak_dokumentalasa.md?ref_type=heads) | Hibajegyzék | A funkcionális hibák dokumentálása, előkészület a funkcionális teszthez |
| [`kulcsalghibak.md`](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/blob/main/Documents/kulcsalgahibak.md?ref_type=heads) | Dokumentáció | A kulcsfontosságú algoritmusok kézi átvizsgálásával azonosított lehetséges hibák összegzése |
| [`project_setup.md`](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/blob/main/Documents/project_setup.md?ref_type=heads) és [`project_setup_poetry.md`](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/blob/main/Documents/project_setup_poetry.md?ref_type=heads) | Dokumentáció | A program környezetének beállítása, függőségek telepítése és futtatási lépések, statikus teszt eszközök beállításával |
| [`Static_test_riport.md`](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/blob/main/Documents/Static_test_riport.md?ref_type=heads) | Riport | A statikus elemző eszközök (Pylint, Flake8) futtatásának eredményei, a 10 legkritikusabb hiba leírásával |
| [`tool_results.txt`](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/blob/main/Documents/tool_results.txt?ref_type=heads) | Tesztkimenet | A Pylint és Flake8 eszközök teljes nyers kimenete, hibaüzenetekkel és figyelmeztetésekkel |
| [`Koztesriport.md`](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/blob/main/Documents/koztesriport.md?ref_type=heads) | Riport | A projekt köztes állapotát összegző jelentés, eddigi eredményekkel és problémákkal |

### Statisztika

| Mérőszám | Érték / Megjegyzés |
|-----------|--------------------|
| Elemzett modulok száma | 6 (`main.py`, `entry.py`, `log.py`, `multi_column.py`, `outputter.py`, `parser.py`, `utils.py`) |
| Feltárt hibák (kulcsalgoritmusok kézi review) | 28 |
| Dokumentált kritikus hibák | 10 |
| Pylint összpontszám | **7.97 / 10** |
| Flake8 eredmény | Főbb hibák: sorhossz-túllépés, `bare except`, lambda hozzárendelés, whitespace és indentálási hibák |
| Leggyakoribb problémák | Túl általános kivételkezelés, hibás import, hiányzó kódolási megadás, lambda hozzárendelés |
| Fő kimenetek | Statikus tesztriport, funkció- és hibadokumentáció, eszközök nyers kimenete |


## Ráfordítás 


| Csapattag | Story pontok (részfeladatok) | Tervezett | Összesen |
|------------|------------------------------|-----------|----------|
| Huszár Attila | 1 + 3 + 1 + 1 + 1            | 5         | 7        |
| Korfanti Dániel Mihály | 1 + 2 + 2                    | 5         | 5        |
| Pósa Levente | 1 + 1 + 1 + 1 + 2 + 2    | 7         | 8       |
| Tóth Benkő Balázs | 1 + 3 + 1                    | 5         | 5        |
| Nagy Norman | 3 + 2                        | 5         | 5        |


## Csúszások és problémák

#### * Ütemterv frissítése
- Típus: Probléma
- Indoklás: Új csapattag belépése miatt újra kellett terveznünk az ütemtervet, ezen kívűl a 3. mérföldkőre újra kellett osztani a feladatokat azok megismerése miatt

#### ** Funkciók feltárása és dokumentálása
- Típus: Csúszás
- Indoklás: A csúszás oka a csapattag túlterheltsége volt a ZH-időszak és a szakdolgozatírás miatt; a dokumentáció pótlásra került

#### *** Kritikus funkcionális hibák dokumentálása
- Típus: Csúszás
- Indoklás: A csúszás oka a csapattag megbetegedése volt; a dokumentáció pótlásra került