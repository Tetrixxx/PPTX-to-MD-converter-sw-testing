# Tesztterv a pptx2md PPTX-ből Markdown-ba konvertáló alkalmazáshoz

## Formai elemek

| Szempont             | Leírás                                                                 |
|----------------------|------------------------------------------------------------------------|
| Egyedi azonosító     | PPTX2MD-TP-2025-001                                                    |
| Cím                  | Tesztterv a pptx2md PPTX-ből Markdown-ba konvertáló alkalmazáshoz      |
| Dátum                | 2025. október 2.                                                       |
| Készítők             | Huszár Attila, Korfanti Dániel Mihály, Pósa Levente, Tóth Benkő Balázs |
| Jóváhagyók           | Szatmári Attila                                                        |

---

## 1. Bevezetés

A pptx2md egy Python nyelvű CLI eszköz, amely PowerPoint prezentációkat konvertál Markdown formátumba.  
A tesztelés célja a funkcionalitás, megbízhatóság és hibakezelés ellenőrzése.

**Tesztelési célok:**

- Statikus kódelemzés
- Fő funkciók validálása
- Parancssori argumentumok kezelése
- Hibakezelés tesztelése
- Dokumentáció a GitLab felületen

---

## 2. Tesztelendő elemek

- `pptx2md.py` (master branch)
- CLI interfész
- Generált `.md` fájlok és képek
- `setup.py` telepítési folyamat

---

## 3. Tesztelendő funkciók

- Szövegkinyerés
- Képek exportálása és hivatkozása
- Jegyzetek kinyerése
- Parancssori argumentumok:
  - bemeneti fájl
  - kimeneti fájl (`--output`)
  - képek könyvtára (`--img-dir`)
- Hibakezelés

---

## 4. Nem tesztelendő funkciók

- Terheléses tesztelés
- Usability tesztelés
- Beágyazott objektumok (videó, hang, Excel)
- Külső könyvtárak belső működése

---

## 5. Feltételezések és korlátozások

### 5.1 Feltételezések

- Feltételezzük, hogy a `pptx2md` projekt telepíthető és működőképes a GitHub-on közzétett forráskód alapján.
- A fejlesztő elérhetővé tette a működő kódot és annak forrását, a szükséges függőségek és telepítési lépések megtalálhatók a `README.md` fájlban.
- A projekt Python környezetben futtatható, és a `requirements.txt` fájlban megadott csomagok elérhetők és kompatibilisek.
- A parancssori használat feltételezett, a felhasználó rendelkezik alapvető CLI ismeretekkel.

### 5.2 Korlátozások

- A projekt nem biztosít grafikus felhasználói felületet (GUI), kizárólag parancssori interfészen keresztül használható.
- A nem ámogatja a régebbi ppt formátumot, csak az újabb pptx formátumot, ezt külön kell elvégezni.
- A működés Python 3 környezethez kötött; más nyelvi környezetekben nem használható közvetlenül.
- A kimeneti fájlok struktúrája a projekt által definiált sablon szerint készül, ettől való eltérés csak forráskód módosítással lehetséges.

---

## 6. Kommunikáció

- A hivatalos kommunikációhoz az Informatikai Intézet által biztosított e-mail címeket használjuk. Ezen a csatornán történik az oktatóval való kapcsolattartás.
- A kurzushoz tartozó Coospace fórum szintén hivatalos kommunikációs csatornának minősül, azonban ott kizárólag nyilvános információk kerülnek megosztásra. Személyes vagy bizalmas információkat kizárólag az intézeti e-mailen keresztül kommunikálunk.
- A projektkommunikáció történhet személyesen vagy online megbeszélések formájában az általunk létrehozott Discord csatornán keresztül. Minden megbeszélésről jegyzőkönyv készül.

---

## 7. Tesztmegközelítés

### 7.1 Teszttípusok

**Statikus teszt:**

- Eszköz: `pylint` vagy `flake8`
- 10 súlyos hiba dokumentálása
- Kézi review kulcsalgoritmusokra

**Funkcionális teszt(black-box):**

- 50 teszteset egyedi `.pptx` fájlokkal
- Teszteset dokumentáció: azonosító, előfeltételek, lépések, elvárt eredmény
- GitLab issue-kban rögzítve

### 7.2 Be- és kilépési feltételek

| Teszttípus        | Belépési feltételek                                                                 | Kilépési feltételek                                                                 |
|-------------------|--------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| Statikus teszt    | Kód elérhető, pylint telepítve                                                       | Riport elkészült, hibák dokumentálva, kritikus hibák javítva                        |
| Funkcionális teszt| Statikus teszt lezárva, stabil verzió elérhető, tesztesetek 80%-a kész, környezet OK| 50 teszteset lefutott, 95% sikeres, nincs kritikus hiba, jegyzőkönyv elkészült      |

### 7.3 Teszttermékek

- Tesztterv (ez a dokumentum)
- GitLab issue-k
- Statikus elemzési riport
- Tesztesetek leírása
- Tesztelési összefoglaló jelentés

### 7.4 Tesztkörnyezet és eszközök

- **Hardver:** PC vagy laptop
- **OS:** Windows 10/11, Ubuntu 22.04, macOS
- **Szoftver:** Python 3.8+, git, python-pptx, lxml, pylint, VS Code, PowerPoint/Impress

---

## 8. Felelősségek

| Szerepkör         | Felelősségi kör                                                                 |
|-------------------|----------------------------------------------------------------------------------|
| Teszt Menedzser   | Jóváhagyás, felügyelet, koordináció, jelentés                                    |
| Szoftvertesztelő  | Tesztterv, tesztesetek, hibajegyek, statikus elemzés                             |
| Fejlesztő         | Hibajavítás, tesztelhető build, hibák elemzése                                   |


| Személy                 | Szerepkör            |
|-------------------------|----------------------|
| Huszár Attila           | Teszt Menedzser      |
| Korfanti Dániel Mihály  | Szoftvertesztelő     |
| Pósa Levente            | Szoftvertesztelő     |
| Tóth Benkő Balázs       | Szoftvertesztelő     |

---

## 9. Ütemterv

![Ütemterv képe](https://git-okt.sed.inf.szte.hu/szoftvertesztel-s-2025/in1091la-16-csoport/alfa/-/raw/main/%C3%BCtemterv.png?ref_type=heads)

---

## 10. Kockázatkezelés

### 10.1 Cél
A kockázatelemzés lényege, hogy előre lássuk, milyen váratlan események ronthatják a projektet vagy a kész szoftver működését, és tervezzünk arra, hogyan lehet ezeket kezelni vagy minimalizálni.  

A kockázatokat két csoportra bontottuk:  
- **Projektkockázatok:** a fejlesztés menetét, határidőket és a csapattagok munkáját érintik.  
- **Termékkockázatok:** a kész szoftver minőségére, stabilitására vagy karbantarthatóságára hatnak.

---

### 10.2 Kockázatmátrix

A kockázatmátrix segítségével láthatjuk, mely események mennyire valószínűek, és mekkora hatással lennének.

![Kockázat mátrix](risk_matrix.png)

> 🟢 = alacsony kockázat  
> 🟡 = közepes kockázat  
> 🔴 = magas kockázat  

---

### 10.3 Azonosított kockázatok és enyhítő intézkedések

| ID | Kockázat | Kategória | Valószínűség | Hatás | Enyhítő intézkedés |
|----|----------|-----------|---------------|--------|------------------|
| R1 | Fejlesztő betegsége vagy kiesése | Projekt | Közepes | Magas | Tudásmegosztás, feladat felelős váltás |
| R2 | Határidő csúszása a tervezési fázisban | Projekt | Közepes | Közepes | Tartalékidő a tervben, fontos részek priorizálása |
| R3 | Verziókezelési hibák, adatvesztés | Termék | Alacsony | Magas | Rendszeres commit és backup, GitHub/remote mentés |
| R4 | Python vagy külső csomag inkompatibilitás | Termék | Közepes | Magas | Függőségek verzióinak rögzítése|
| R5 | Tesztelő eszköz (pylint, flake8) hibája | Termék | Alacsony | Közepes | Alternatív eszköz kipróbálása, manuális ellenőrzés |
| R6 | Csapaton belüli kommunikációs nehézségek | Projekt | Közepes | Közepes | Heti rövid meeting, megbeszélés dokumentálása |
| R7 | Formázási hibák vagy képek elcsúszása konverziókor | Termék | Közepes | Magas | Többféle `.pptx` tesztfájl, kézi ellenőrzés, gyors javítás |
| R8 | Tesztkörnyezet beállítási hibák | Projekt | Alacsony | Magas | Részletes setup útmutató, automatizált script a főbb lépésekhez, így nagy része gyorsan beállítható |

---

### 10.4 Összegzés

A legtöbb kockázatunk közepes vagy alacsony szintű, és a magas kockázatú eseményekhez (például fejlesztő kiesése, csomag inkompatibilitás, formázási hibák) próbáltunk valamilyen életszerű enyhítő intézkedést készíteni.  

Mivel a csapat kicsi és a projekt rövid ideig tart, a kockázatkezelésünk inkább **megelőző jellegű és gyors reagálásra épül** – ha probléma adódik, igyekszünk azonnal javítani.

---

## 11. Hivatkozások

- [Projekt Repository](https://github.com/ssine/pptx2md)
- Projekt Specifikáció: `PPTX2MD_ReqSpec_v1.0.docx`
- Tesztelési Szabvány: IEEE-829

---





