# Fejlesztői környezet beállítása poetry-vel

Ez a leírás segít a projekt beüzemelésében, a függőségek telepítésében és az eszközök beállításában fejlesztéshez és teszteléshez.

---

## Környezet előkészítése

1. **Poetry telepítése:**
   ```bash
   pip install poetry
   ```

2. **Python verziók listázása:**
   ```bash
   py --list
   ```

3. **Python 3.11 letöltése (ha még nincs telepítve):**
   - [Python 3.11.0 letöltése](https://www.python.org/downloads/release/python-3110)
   - Telepítéskor "*Add Python 3.11 to PATH*" bejelölése


4. **Python 3.11 elérési útvonalának lekérése:**
   ```bash
   py -3.11 -c "import sys; print(sys.executable)"
   ```
   - Jegyezd fel a kimenetet (ez a Python 3.11 futtatható fájl útvonala).


5. **Poetry beállítása, hogy a 3.11-es Python verziót használja:**
   ```bash
   poetry env use "PATH"
   ```
   *(A `PATH` helyére a fenti parancs kimenetét másold.)*


6. **Projekt gyökerébe lépés:**
   ```bash
   cd alfa
   ```

7. **Függőségek telepítése:**
   ```bash
   poetry install
   ```
   
8. **Sikeres setup ellenőrzése**
   ```bash
   poetry run pptx2md --help
   ```

---

## CLI tesztelés

1. **Projekt gyökerébe lépés:**
   ```bash
   cd alfa
   ```

2. **Segítség megjelenítése:**
   ```bash
   poetry run pptx2md --help
   ```

3. **Tesztfuttatás:**
   ```bash
   poetry run pptx2md file-name.pptx -o output.md
   ```
   - A projekt gyökerében elérhető egy hello.pptx teszt fájl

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
   poetry run pptx2md file-name.pptx -o output.md
   ```
   - A projekt gyökerében elérhető egy hello.pptx teszt fájl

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
   poetry run pptx2md file-name.pptx -o output.md
   ```
   - A projekt gyökerében elérhető egy hello.pptx teszt fájl

---

## Statikus tesztelési eszközök

> A `poetry.lock` és `pyproject.toml` fájlokban ezek már fel vannak véve, de ha szükséges, telepíthetők manuálisan is:
```bash
  poetry add --group dev pylint flake8 black
```

> A repóban megtalálhatók a konfigurációs fájlok:
> - `.pylintrc`
> - `.flake8`

### Lint, Flake8 és formázás futtatása:

**Pylint:**
```bash
  poetry run pylint pptx2md
```

**Flake8:**
```bash
  poetry run flake8 pptx2md
```

**Formázás ellenőrzése (módosítás nélkül):**
```bash
  poetry run black --check pptx2md
```

**Kód formázása automatikusan:**
```bash
  poetry run black pptx2md
```

---

A projekt most készen áll a futtatásra és a fejlesztésre.
