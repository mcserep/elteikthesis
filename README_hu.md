# ELTE IK szakdolgozat és diplomamunka sablon

A [elteikthesis_hu.tex](elteikthesis_hu.tex) és a belőle előálló [elteikthesis_hu.pdf](elteikhesis_hu.pdf) szolgál kiindulási példaként.
A sablon alkalmazza a szakdolgozatra / diplomamunkára vonatkozó formai előírásokat, valamint elkészíti a megadott metaadatok alapján a címlapot. A példa dokumentum tartalmi fejezetei a BSc szakdolgozat tipikus felépítését tükrözik.
A formai megkötések az ELTE Informatikai Kar szabályzatában rögzítetteknek felelnek meg, de általánosan (a megfelelő módosításokkal) alkalmazható más egyetemek dolgozataihoz is.

A sablon tartalmazza az egy és két oldalas nyomtatáshoz szükséges beállításokat is (ld. `twoside` paraméter), alapértelmezetten a javasolt egy oldalas nyomtatásra konfigurált. (Érdemes figyelembe venni, hogy 20-nál kevesebb lapszám kemény kötésben furcsán mutat, továbbá az ábrák könnyen átütnek az általános 80g/m<sup>2</sup> fénymásolópapíron).
A sablon magyar és angol nyelvű dokumentumok elkészítését is támogatja (ld. `\documentlang` parancs).

## Fordítás

```bash
# elteikthesis_hu.aux fájl generálása
# (PDF fájl még hibás hivatkozásokat fog tartalmazni)
pdflatex elteikthesis_hu.tex
# Irodalomjegyzék generálása
biber elteikthesis_hu
# Jelölésjegyzék generálása (ha szükséges)
makeindex -s nomencl.ist -t elteikthesis_hu.nlg \
  -o elteikthesis_hu.nls elteikthesis_hu.nlo
# Végleges PDF fájl generálása
pdflatex elteikthesis_hu.tex
```

A fordításhoz tetszőleges fejlesztő környezet is használható (pl. [TexStudio](https://www.texstudio.org/)), ugyanezen utasítások kiadásával.

## Kódblokkok szintaxis kiemelése

A *minted* csomag támogatott a forráskódok szedésére és szintaxis kiemelésére. Használatához szükséges a Python interpreter és a `Pygments` csomag telepítése.
Lásd az `elteikthesis_minted.tex` fájlt példaként és ezt a [dokumentációt](https://www.overleaf.com/learn/latex/Code_Highlighting_with_minted).

## Overleaf

Az *Overleaf* egy ingyenes, könnyen használható, kollaboratív, online LaTeX szerkesztő. Hasonló, mint például a Google Docs, de LateX dokumentumokhoz.
Az ELTE IK szakdolgozat és diplomamunka sablon legfrissebb kiadását [Overleafen is megtalálod](https://www.overleaf.com/latex/templates/elte-fi-thesis-template/scjzzzbjvwfz).

## MI-használat dokumentálása

Az [ELTE IK 1/2026 (III.26.) sz. dékáni utasítása](https://www.inf.elte.hu/dstore/document/327235/1_2026_sz_dekani_utasitas.pdf) (3. pont és 3. sz. melléklet; a hatályos szabályzat és nyilatkozatminták az [ELTE IK MI-szabályzat oldalán](https://www.inf.elte.hu/mesterseges-intelligencia-szabalyzat) érhetők el) értelmében a mesterséges intelligencia szakdolgozatokban és diplomamunkákban történő felhasználásának dokumentálása három részből áll:

* **Áttekintő összefoglalás a dolgozatban:** A teljes dolgozatra vonatkozó MI-használati összefoglalást a lokalizált `\aiusagelabel` szakaszcímmel és táblázatfejléc-címkékkel (`\aipurposelabel`, `\aimethodlabel`, `\aitoollabel`, `\aipartlabel`) lehet elhelyezni (lásd a `samples_hu/impl.tex` példáját). BSc szakdolgozat esetén ez jellemzően a fejlesztői dokumentáció, míg MSc diplomamunka esetén a módszertani fejezet része. Hosszabb, részletes táblázat mellékletbe is helyezhető, amennyiben maga az összefoglalás szerepel a megfelelő fejezetben és hivatkozik a mellékletre.
* **Aláírt hallgatói nyilatkozat (3. sz. melléklet):** A dátummal és aláírással ellátott nyilatkozatot akkor is kötelező csatolni a beadott munkához, ha MI-eszköz nem került felhasználásra (a megfelelő opció bejelölésével). Csatolható külön fájlként, vagy belefűzhető a PDF-be az `elteikthesis_hu.tex` fájlban kikommentezett `\includepdf` sor segítségével.
* **Helyszíni jelölés:** Az MI-használatot a felhasználás helyén is jelölni kell (pl. a szövegben lábjegyzetben vagy a forráskódban kommentben).

## Fontosabb függőségi csomagok

**Képkezelés:**

* Minimális és maximális méret: [adjustbox](https://ctan.org/pkg/adjustbox)
* Alábrák: [subcaption](https://ctan.org/pkg/subcaption)
* Forgatás: [rotating](https://ctan.org/pkg/rotating)

**Táblázatkezelés:**

* Oszlopok és sorok egyesítése: [multirow](https://ctan.org/pkg/multirow)
* Tördelhető táblázat: [longtable](https://ctan.org/pkg/longtable)
* Cellatartalom vertikális igazítása: [array](https://ctan.org/pkg/array)
* Többsoros cellák (sortörés): [makecell](https://ctan.org/pkg/makecell)

**Felsorolások:**

* Szoros térközű felsorolások: [paralist](https://ctan.org/pkg/paralist)

**Matematika és algoritmusok:**

* Matematikai formulák: [amsmath](https://ctan.org/pkg/amsmath)
* Matematikai definíciók: [amsthm](https://ctan.org/pkg/amsthm)
* Matematikai szimbólumok: [amsfonts](https://ctan.org/pkg/amsfonts)
* Algoritmusok: [algpseudocode](https://www.ctan.org/pkg/algorithmicx)
* Kódblokkok: [listingsutf8](https://ctan.org/pkg/listingsutf8), [minted](https://ctan.org/pkg/minted)

**Egyebek:**

* Teendők: [todonotes](https://ctan.org/pkg/todonotes)

## Előre definiált tételszerű bekezdések

* *definition*: Definíció
* *theorem*: Tétel
* *remark*: Emlékeztető
* *note*: Megjegyzés
