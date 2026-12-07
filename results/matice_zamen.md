# Matice zámen pre text a obrázky

**TN** sú správne klasifikované negatívne položky, **FP** sú negatívne položky označené ako pozitívne, **FN** sú prehliadnuté pozitívne položky a **TP** sú správne zachytené pozitívne položky. Počet pozitív je FN + TP. Súčet štyroch buniek je veľkosť testu.

## Väčšie testy klasických modelov

Počty sú prevzaté z matíc zámen vypísaných v notebookoch. Z textových matíc sú v hlavnom prehľade vypočítané precision `TP / (TP + FP)` a recall `TP / (TP + FN)` na štyri desatinné miesta. [Textový notebook](../notebooks/lm_text_analysis.ipynb) · [Obrazový notebook](../notebooks/lm_picture_analysis.ipynb)

| Modalita | Kategória | Model | TN | FP | FN | TP | Spolu |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Text | `violence` | LinearSVC | 1 920 | 42 | 15 | 23 | 2 000 |
| Text | `violence` | Logistická regresia | 1 917 | 45 | 13 | 25 | 2 000 |
| Text | `violence` | Random Forest | 1 829 | 133 | 23 | 15 | 2 000 |
| Text | `sexual` | LinearSVC | 1 885 | 10 | 49 | 56 | 2 000 |
| Text | `sexual` | Logistická regresia | 1 847 | 48 | 33 | 72 | 2 000 |
| Text | `sexual` | Random Forest | 1 892 | 3 | 56 | 49 | 2 000 |
| Obrázky | `violence` | ResNet‑18 | 274 | 26 | 0 | 300 | 600 |
| Obrázky | `violence` | MobileNet V3 Large | 289 | 11 | 4 | 296 | 600 |
| Obrázky | `sexual` | ResNet‑18 | 281 | 19 | 14 | 286 | 600 |
| Obrázky | `sexual` | MobileNet V3 Large | 295 | 5 | 10 | 290 | 600 |

## Piloty na spoločných vzorkách

Počty sú dopočítané z metrík v CSV a z počtov oboch tried v uložených výstupoch notebookov. Každému riadku zodpovedá práve jedna celočíselná matica, ktorá po zaokrúhlení reprodukuje uložené metriky. Z matíc sa dá zistiť počet chýb každého modelu. Na určenie, pri ktorých položkách sa chyby modelov prekrývali, by boli potrebné predikcie po položkách. [Textové CSV](text_baseline_vs_gemini-3.5-flash-lite.csv) · [Obrazové CSV](image_baseline_vs_gemini-3.5-flash-lite.csv) · [Textový pilot](../notebooks/llm_text_analysis.ipynb) · [Obrazový pilot](../notebooks/vlm_picture_analysis.ipynb)

| Modalita | Kategória | Model | TN | FP | FN | TP | Spolu |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Text | `violence` | LinearSVC | 58 | 1 | 1 | 0 | 60 |
| Text | `violence` | Logistická regresia | 58 | 1 | 1 | 0 | 60 |
| Text | `violence` | Random Forest | 52 | 7 | 1 | 0 | 60 |
| Text | `violence` | Gemini | 56 | 3 | 0 | 1 | 60 |
| Text | `sexual` | LinearSVC | 55 | 1 | 1 | 3 | 60 |
| Text | `sexual` | Logistická regresia | 53 | 3 | 0 | 4 | 60 |
| Text | `sexual` | Random Forest | 56 | 0 | 2 | 2 | 60 |
| Text | `sexual` | Gemini | 56 | 0 | 0 | 4 | 60 |
| Obrázky | `violence` | ResNet‑18 | 33 | 4 | 0 | 23 | 60 |
| Obrázky | `violence` | MobileNet V3 Large | 35 | 2 | 0 | 23 | 60 |
| Obrázky | `violence` | Gemini | 36 | 1 | 2 | 21 | 60 |
| Obrázky | `sexual` | ResNet‑18 | 34 | 3 | 3 | 20 | 60 |
| Obrázky | `sexual` | MobileNet V3 Large | 36 | 1 | 0 | 23 | 60 |
| Obrázky | `sexual` | Gemini | 37 | 0 | 21 | 2 | 60 |

[Späť na výskumný záznam](vyskumny_zaznam_porovnanie_cnn_baseline_a_vlm.md)
