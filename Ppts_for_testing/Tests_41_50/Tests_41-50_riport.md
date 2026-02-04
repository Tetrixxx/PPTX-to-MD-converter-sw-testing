# PPTX → MD konverzió ellenőrzés (41–50. esetek)

## Review comments
- **PPT:** szerkesztői megjegyzés
- **Elvárt MD:**   
- **Megállapítás:** ❌ Nem írta md-ben a megjegyzéseket

---

## Protected content
- **PPT:** jelszóvédett rész
- **Elvárt MD:** 
- **Megállapítás:** ❌ A PPT jelenleg jelszóval van védve a szerkesztőségtől. Ha jelszóval védett lenne az egész PPT, akkor a program nyilván nem tudja leolvasni

---

## Notes + author meta
- **PPT:** jegyzet szerzővel
- **Elvárt MD:** Notes (Author: …): + blockquote  
- **Megállapítás:** ❌ Nem írt ki semmit

---

## Képaláírás
- **PPT:** caption
- **Elvárt MD:** Caption: … 
- **Megállapítás:** ⚠️ Leírja a caption-t, de "Caption:"-t az elején nem

---

## Checkbox lista
- **PPT:** check ikonok
- **Elvárt MD:** - [x] / - [ ] ha felismerhető
- **Megállapítás:** ❌ Figyelmen kívül hagyta a checkboxokat

---

## Háttérkép
- **PPT:** full-slide background
- **Elvárt MD:** szöveg +
- **Megállapítás:** ❌ Nem érzékelte a képet a háttérben

---

## Metaadatok
- **PPT:** Author + Created
- **Elvárt MD:** dokumentum tetején meta komment
- **Megállapítás:** ❌ Nem érzékelte a metaadatokat

---

## Betűszínek
- **PPT:** színezett szavak
- **Elvárt MD:** sima szöveg + 
- **Megállapítás:** ❌ Kevés színt állapított meg a szövegekben, és nincsenek megfelelően tagolva

---

## Grouped objects
- **PPT:** csoportosított ikon+szöveg
- **Elvárt MD:** szövegek sorban +
- **Megállapítás:** ❌ A szövegdobozt érzékelte, csak a csoportosított ikonokat nem

---

## Nagy prezentáció
- **PPT:** 200 slide
- **Elvárt MD:** teljes MD export +  
- **Megállapítás:** ✔️ Hibamentesen konvertálta át a 200 diás PPT-t
