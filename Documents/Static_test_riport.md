# Statikus teszt riport a pptx2md-en futtatott kódelemző eszközök használatával

## Formai elemek

| Szempont             | Leírás                                                                 |
|----------------------|------------------------------------------------------------------------|
| Egyedi azonosító     | PPTX2MD-STR-2025-001                                                    |
| Cím                  | Statikus teszt riport a pptx2md-en futtatott kódelemző eszközök használatával |
| Dátum                | 2025. november 4.                                                       |
| Készítők             | Pósa Levente                                                            |
| Jóváhagyók           | Korfanti Dániel Mihály                                                  |

---

## Összefoglaló

Ez a statikus teszt riport a pptx2md projekt kódminőségét elemzi Pylint és Flake8 eszközök segítségével. A projekt 7.97/10-es Pylint pontszámot ért el, amely elfogadható szint, azonban több kritikus és magas prioritású hiba is azonosításra került, melyek javítása ajánlott a stabilitás és karbantarthatóság növelése érdekében. A riport fókuszál a hibás importálásra, nem megfelelő kivételkezelésre, valamint a kód stílus és komplexitási problémáira.

---

## 1. Pylint eredménye

- **Összpontszám**: 7.97/10
- **Leggyakoribb hibák**:
  - F-string helyett nem optimális string formázás (`W1203`, `C0209`)
  - Túl általános kivételkezelés (`W0702`, `W0718`)
  - Túl sok lokális változó vagy ág (`R0914`, `R0912`)
  - Külső import nem a fájl elején (`C0415`)
  - Nem specifikált karakterkódolás fájlmegnyitáskor (`W1514`)
  - Hibás import (`E0401`)
  - Lambda hozzárendelés (`C3001`)
  - Felesleges `return` utáni `else` (`R1705`)
  - Felesleges zárójelek `return` után (`C0325`)

---

## 2. Flake8 eredménye

- **Leggyakoribb hibák**:
  - Sorhossz túllépés (`C0301`)
  - Bare `except` használata (`E722`)
  - Lambda hozzárendelés (`E731`)
  - Sorvégi whitespace (`W291`)
  - Sorvégi bináris operátor utáni sortörés (`W504`)
  - Nem illeszkedő indentálás (`E131`)

---

## 3. 10 súlyos hiba dokumentálása és prioritásuk

| Sorszám | Modul/Fájl                  | Sor | Hibakód  | Leírás                                                                 | Prioritás   |
|--------|------------------------------|-----|----------|------------------------------------------------------------------------|--------------|
| 1      | `pptx2md/image.py`           | 33  | E0401    | A `wand.image` importálása sikertelen – hiányzó vagy hibás csomag.     | Kritikus     |
| 2      | `pptx2md/parser.py`          | 173 | E0601    | Az `Image` változó használata hozzárendelés előtt – futási hiba veszélye. | Kritikus     |
| 3      | `pptx2md/multi_column.py`    | 166 | E0702    | Tuple típusú kivétel dobása – csak osztály vagy példány engedélyezett. | Kritikus     |
| 4      | `pptx2md/outputter.py`       | 107 | E1111    | Visszatérési érték nélküli függvény eredményének hozzárendelése.       | Magas        |
| 5      | `pptx2md/parser.py`          | 104 | E722     | Bare `except` használata – nem biztonságos kivételkezelés.             | Magas        |
| 6      | `pptx2md/utils.py`           | 39  | W1514    | `open()` használata explicit karakterkódolás nélkül.                   | Közepes      |
| 7      | `pptx2md/outputter.py`       | 178 | C3001    | Lambda hozzárendelés – javasolt `def` használata.                      | Közepes      |
| 8      | `pptx2md/multi_column.py`    | 51  | R0917    | Túl sok pozicionális paraméter (7/5) – refaktorálás szükséges.         | Közepes      |
| 9      | `pptx2md/parser.py`          | 129 | W0613    | Nem használt paraméterek (`config`, `slide_idx`) – tisztítás javasolt.| Alacsony     |
| 10     | `pptx2md/parser.py`          | 151 | W0603    | `global` kulcsszó használata – kerülendő a globális állapot módosítása.| Alacsony     |

---

## 4. Kockázatelemzés

- Az **E0401 import hiba** kritikus, mert a `wand.image` hiánya megakadályozhatja az képfeldolgozási funkciók működését, ami a pptx prezentációk képeinek helytelen konvertálódását eredményezheti.
- Az **E0601 futási hiba veszély** az `Image` változó használatával instabil működést és váratlan leállásokat okozhat.
- A hibás **kivételkezelési megoldások** (tuple kivétel dobása, bare except) biztonsági és hibakeresési problémákat vethetnek fel, valamint nehezítik a hibák lokalizálását éles környezetben.
- A **kód komplexitás és túlzott paraméterhasználat** nehezíti a kód karbantartását és új funkciók biztonságos bevezetését.