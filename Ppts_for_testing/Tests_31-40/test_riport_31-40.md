# PPTX → MD konverzió ellenőrzés (31–40. esetek)

## Videó beágyazás (MP4)
- **PPT:** MP4 videó
- **Elvárt MD:** `<!-- video omitted -->` + opcionális thumbnail
- **Megállapítás:** ✘ Nincs kimenet, a videó teljes mértékben figyelmen kívül marad.

---

## Hang beágyazás (MP3)
- **PPT:** MP3 audio fájl
- **Elvárt MD:** `<!-- audio omitted -->`
- **Megállapítás:** ✘ Képként jelenik meg (`![](img%5CTest_32_0.png)`), nem audio jelölésként.

---

## Unicode és emoji karakterek
- **PPT:** `áéíóöőúüű ÁÉÍÓÖŐÚÜŰ 😊`
- **Elvárt MD:** UTF-8 karakterek megőrzése
- **Megállapítás:** ✔ Az összes karakter helyesen megőrzött.

---

## RTL (jobbról-balra) szöveg
- **PPT:** Arab szöveg: `هذا نص عربي تجريبي لاختبار معالجة النصوص من اليمين إلى اليسار.`
- **Elvárt MD:** Szöveg megőrzése + opcionális `<!-- RTL text preserved -->`
- **Megállapítás:** ✔ Az RTL szöveg helyesen megőrzött.

---

## Matematikai képlet
- **PPT:** `𝑥=(−𝑏±√(𝑏^2−4𝑎𝑐))/2𝑎`
- **Elvárt MD:** `$$ … $$` vagy `<!-- equation omitted -->`
- **Megállapítás:** ✘ Nincs kimenet, a képlet teljesen figyelmen kívül marad.

---

## Kódrészlet (monospace font)
- **PPT:** `print"Hello, world!"` monospace karakterekkel
- **Elvárt MD:** Kódblokk formátum
- **Megállapítás:** ⚠ A szöveg átkerült (`print"Hello\, world\!"`), de nincs kódblokk formázás.

---

## Többnyelvű szöveg
- **PPT:** Magyar és angol bekezdések külön textboxokban
- **Elvárt MD:** Két bekezdés + opcionális `<!-- lang -->` megjegyzés
- **Megállapítás:** ✔ Mindkét bekezdés helyesen átkerült, külön sorokban.

---

## Alakzat szöveggel
- **PPT:** Zöld kör "OK" felirattal
- **Elvárt MD:** Egyszerű szöveg + `<!-- from shape -->` megjegyzés
- **Megállapítás:** ✘ Nincs kimenet, az alakzaton belüli szöveg nem kerül kiolvasásra.

---

## Cím nélküli dia
- **PPT:** Dia alcímmel, de cím elem nélkül
- **Elvárt MD:** Automatikus cím: `## Slide N`
- **Megállapítás:** ⚠ Az alcím címként jelenik meg (`# This is a sample subtitle`), nincs automatikus "Slide N" generálás.

---

## Duplikált diák
- **PPT:** Két azonos dia címmel és alcímmel
- **Elvárt MD:** Mindkét dia megjelenik a kimenetben
- **Megállapítás:** ⚠ Mindkét dia tartalma átkerült, de a formázás nem egyértelmű, összevontnak tűnik.
