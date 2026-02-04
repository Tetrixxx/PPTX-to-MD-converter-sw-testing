# PPTX → MD konverzió ellenőrzés (21–30. esetek)

## Belső link
- **PPT:** Slide 5-re mutat
- **Elvárt MD:** Belső linket figyelmen kívül hagyja  
- **Megállapítás:** ✔ A belső hivatkozás nem került át, csak a cél slide tartalma jelent meg.

---

## Speaker notes
- **PPT:** Slide + 2 mondat jegyzet
- **Elvárt MD:** > átkovertálja a jegyzeteket  
- **Megállapítás:** ✔ A jegyzetek átkonvertálva, láthatóak MD-ben.

---

## Csak jegyzet (üres slide)
- **PPT:** Nincs tartalom
- **Elvárt MD:** Jelzés üres slide-ról  
- **Megállapítás:** ✔ Az MD jelzi, hogy a slide üres, csak a jegyzetek szerepelnek.

---

## Animációk
- **PPT:** Beúszás
- **Elvárt MD:** Animációk elhagyva  
- **Megállapítás:** ✔ Az animációs metaadatok nem kerültek át, csak a szöveg.

---

## Rejtett slide
- **PPT:** Hidden slide
- **Elvárt MD:** Ignorálja a taget → átkonvertálja a diát  
- **Megállapítás:** ✔ A rejtett jelölés figyelmen kívül hagyva, tartalom átkerült.

---

## Slide master / placeholder
- **PPT:** Masterből jön tartalom
- **Elvárt MD:** Konkrét tartalom  
- **Megállapítás:** ✔ A master placeholder szövege átkerült MD-be.

---

## Footer, date
- **PPT:** © 2025 Cég, dátum
- **Elvárt MD:** Footer sor  
- **Megállapítás:** ✔ A footer és dátum sor megjelenik MD-ben.

---

## Átfedő textboxok
- **PPT:** Overlay
- **Elvárt MD:** Külön bekezdések  
- **Megállapítás:** ✔ Mindkét textbox külön bekezdésként szerepel MD-ben.

---

## Szöveg képen
- **PPT:** Overlay
- **Elvárt MD:** Szöveg külön + kép, megjegyzéssel  
- **Megállapítás:** ✔ A szöveg külön sorban, a kép placeholder megjegyzéssel átkerült.

---

## SVG / vektor
- **PPT:** SVG
- **Elvárt MD:** Kép  
- **Megállapítás:** ✔ Az SVG tartalom szövegesen jelölve, kép helyettesítve.
