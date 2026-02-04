# Fejlesztői környezet beállítása Poetry nélkül

Ez a leírás segít a projekt beüzemelésében, a függőségek telepítésében és az eszközök beállításában fejlesztéshez és teszteléshez.

---

## Környezet előkészítése

1. **Python verziók listázása:**
   ```bash
   py --list
   ```

2. **Python 3.11 letöltése (ha még nincs telepítve):**
   - [Python 3.11.0 letöltése](https://www.python.org/downloads/release/python-3110)
   - Telepítéskor *Add Python 3.11 to PATH* bejelölése

3. **Projekt gyökerébe lépés:**
   ```bash
   cd alfa
   ```

4. **A pptx2md csomag telepítése:**
   ```bash
   pip install pptx2md
   ```

5. **Sikeres setup ellenőrzése:**
   ```bash
   pptx2md --help
   ```

---

## CLI tesztelés

1. **Projekt gyökerébe lépés:**
   ```bash
   cd alfa
   ```

2. **Segítség megjelenítése:**
   ```bash
   pptx2md --help
   ```

3. **Tesztfuttatás:**
   ```bash
   pptx2md file-name.pptx -o output.md
   ```
   - A projekt gyökerében elérhető egy `hello.pptx` teszt fájl

---

## Egyszerű futtatás a `Ppts_for_testing` mappából

Ha a csomag már telepítve van, egyszerűen futtasd a következőt:
```bash
cd Ppts_for_testing
pptx2md file-name.pptx
```
Ez a parancs a `.pptx` fájlt Markdown formátumú `.md` fájllá alakítja.

---

## PyCharm beállítása

1. **Projekt megnyitása:**
   ```
   File → Open → alfa
   ```

2. **Interpreter beállítása:**
   ```
   File → Settings → Project: alfa → Python Interpreter
   ```
   - Ha látszik a 3.11-es interpreter → **válaszd ki**
   - Ha nem látszik → **Show All → Add New Interpreter (+) → Add Local Interpreter**
   - Base Python → **3.11 (PATH)** → OK

3. **Terminálban teszteld:**
   ```bash
   pptx2md file-name.pptx -o output.md
   ```

---

## Visual Studio Code beállítása

1. **Projekt megnyitása:**
   ```
   File → Open Folder → alfa
   ```

2. **Python extension telepítése:**
   ```
   Extensions → Keresés: @id:ms-python.python → Install
   ```

3. **Terminálban teszteld:**
   ```bash
   pptx2md file-name.pptx -o output.md
   ```
   - A projekt gyökerében elérhető egy `hello.pptx` teszt fájl

---

## Statikus tesztelési eszközök (flake8, pylint, black)

Ha szeretnéd lefuttatni a kódelemző és formázó eszközöket, telepítsd őket `pip`-pel:

```bash
pip install flake8 pylint black
```

> A repóban megtalálhatók a konfigurációs fájlok:
> - `.pylintrc`
> - `.flake8`

### Lint, Flake8 és formázás futtatása:

**Pylint:**
```bash
pylint pptx2md
```

**Flake8:**
```bash
flake8 pptx2md
```

**Formázás ellenőrzése (módosítás nélkül):**
```bash
black --check pptx2md
```

**Kód formázása automatikusan:**
```bash
black pptx2md
```

---

A projekt most készen áll a futtatásra és a fejlesztésre.
