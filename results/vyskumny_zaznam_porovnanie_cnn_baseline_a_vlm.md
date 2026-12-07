# Výskumný záznam o moderovaní textu a obrázkov

MobileNet V3 Large dosiahol najvyššie F1 v oboch obrazových kategóriách na väčšom teste aj v porovnaní s Gemini. V textovom pilote malo Gemini najvyššie F1 v oboch kategóriách. Vzorka `violence` obsahovala iba jeden pozitívny text a vzorka `sexual` štyri, takže výsledok textového porovnania výrazne závisí od jednotlivých príkladov.

## Nastavenie a veľkosť testov

| Modalita | Kategória | Test klasických modelov, pozitíva / všetky | Pilot s Gemini, pozitíva / všetky |
| --- | --- | ---: | ---: |
| Text | `violence` | 38 / 2 000 | 1 / 60 |
| Text | `sexual` | 105 / 2 000 | 4 / 60 |
| Obrázky | `violence` | 300 / 600 | 23 / 60 |
| Obrázky | `sexual` | 300 / 600 | 23 / 60 |

**Text.** Experiment vychádza z prvých 10 000 komentárov. Textová kategória `violence` spája štítky `threat`, `severe_toxic` a `identity_hate`. Kategória `sexual` používa štítok `obscene`. Klasické modely dostávajú vyčistené texty reprezentované pomocou TF‑IDF. Gemini spracúva pôvodný text skrátený na najviac 3 000 znakov. [Textový baseline](../notebooks/lm_text_analysis.ipynb) · [Textový pilot](../notebooks/llm_text_analysis.ipynb)

**Obrázky.** Pre každú kategóriu bolo 2 400 tréningových a 600 testovacích obrázkov. Na GPU sa trénovali klasifikačné hlavy predtrénovaných ResNet‑18 a MobileNet V3 Large počas troch epoch. CNN pri teste dostali vstup 224 × 224 px. Gemini dostalo RGB obrázky s dlhšou stranou najviac 512 px. [Obrazový baseline](../notebooks/lm_picture_analysis.ipynb) · [Obrazový pilot](../notebooks/vlm_picture_analysis.ipynb)

Obe modality používajú stratifikované rozdelenie 80/20 s `random_state=42`. V každom dokončenom pilote hodnotili klasické modely a Gemini **rovnakých 60 testovacích položiek** danej kategórie. Pri porovnaní s Gemini preto používaj čísla z pilotu. Väčšie testy poskytujú samostatný pohľad na klasické modely.

## Výsledky klasických modelov na väčších testoch

Precision, recall a F1 sa vzťahujú na pozitívnu triedu. Tučným písmom je označené najvyššie F1 v danej modalite a kategórii.

| Modalita | Kategória | Model | Accuracy | Precision | Recall | F1 |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Text | `violence` | LinearSVC | 0,9715 | 0,3538 | 0,6053 | 0,4466 |
| Text | `violence` | Logistická regresia | 0,9710 | 0,3571 | 0,6579 | **0,4630** |
| Text | `violence` | Random Forest | 0,9220 | 0,1014 | 0,3947 | 0,1613 |
| Text | `sexual` | LinearSVC | 0,9705 | 0,8485 | 0,5333 | **0,6550** |
| Text | `sexual` | Logistická regresia | 0,9595 | 0,6000 | 0,6857 | 0,6400 |
| Text | `sexual` | Random Forest | 0,9705 | 0,9423 | 0,4667 | 0,6242 |
| Obrázky | `violence` | ResNet‑18 | 0,9567 | 0,9202 | 1,0000 | 0,9585 |
| Obrázky | `violence` | MobileNet V3 Large | 0,9750 | 0,9642 | 0,9867 | **0,9753** |
| Obrázky | `sexual` | ResNet‑18 | 0,9450 | 0,9377 | 0,9533 | 0,9455 |
| Obrázky | `sexual` | MobileNet V3 Large | 0,9750 | 0,9831 | 0,9667 | **0,9748** |

Pri textovom `violence` dáva predikovanie výlučne negatívnej triedy accuracy 98,10 % a zachytí nula pozitív. Logistická regresia zachytila 25 z 38 pozitív. Pri textovom `sexual` zachytila 72 zo 105 pozitív, o 16 viac než LinearSVC, za cenu 48 falošne pozitívnych predikcií oproti 10 pri LinearSVC. [Matice zámen](matice_zamen.md#väčšie-testy-klasických-modelov)

## Porovnanie s Gemini na spoločných vzorkách

Gemini (`gemini-3.5-flash-lite`) v oboch pilotoch dostalo zero-shot prompt s opisom kategórie a požiadavkou na štítok `0` alebo `1`. Použitá teplota bola `0.0` a limit výstupu 32 tokenov. V tabuľke je každý model raz. Riadok `baseline_best` v pôvodnom textovom CSV opakuje výsledok jedného z uvedených klasických modelov. [Textové CSV](text_baseline_vs_gemini-3.5-flash-lite.csv) · [Obrazové CSV](image_baseline_vs_gemini-3.5-flash-lite.csv)

| Modalita | Kategória | Model | Accuracy | Precision | Recall | F1 | Čas behu (s) |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Text | `violence` | LinearSVC | 0,9667 | 0,0000 | 0,0000 | 0,0000 | 0,65 |
| Text | `violence` | Logistická regresia | 0,9667 | 0,0000 | 0,0000 | 0,0000 | 0,13 |
| Text | `violence` | Random Forest | 0,8667 | 0,0000 | 0,0000 | 0,0000 | 1,32 |
| Text | `violence` | Gemini | 0,9500 | 0,2500 | 1,0000 | **0,4000** | 544,26 |
| Text | `sexual` | LinearSVC | 0,9667 | 0,7500 | 0,7500 | 0,7500 | 0,04 |
| Text | `sexual` | Logistická regresia | 0,9500 | 0,5714 | 1,0000 | 0,7273 | 0,04 |
| Text | `sexual` | Random Forest | 0,9667 | 1,0000 | 0,5000 | 0,6667 | 0,17 |
| Text | `sexual` | Gemini | 1,0000 | 1,0000 | 1,0000 | **1,0000** | 466,15 |
| Obrázky | `violence` | ResNet‑18 | 0,9333 | 0,8519 | 1,0000 | 0,9200 | 1,95 |
| Obrázky | `violence` | MobileNet V3 Large | 0,9667 | 0,9200 | 1,0000 | **0,9583** | 0,89 |
| Obrázky | `violence` | Gemini | 0,9500 | 0,9545 | 0,9130 | 0,9333 | 651,98 |
| Obrázky | `sexual` | ResNet‑18 | 0,9000 | 0,8696 | 0,8696 | 0,8696 | 0,55 |
| Obrázky | `sexual` | MobileNet V3 Large | 0,9833 | 0,9583 | 1,0000 | **0,9787** | 0,54 |
| Obrázky | `sexual` | Gemini | 0,6500 | 1,0000 | 0,0870 | 0,1600 | 626,10 |

- **Text `violence`.** Všetky tri klasické modely prehliadli jediný pozitívny text. Gemini ho zachytilo a tri negatívne texty označilo ako pozitívne.
- **Text `sexual`.** Gemini zachytilo všetky štyri pozitívne texty. Z klasických modelov ich všetky zachytila aj logistická regresia, ktorá zároveň označila tri negatívne texty ako pozitívne.
- **Obrázky `violence`.** Gemini zachytilo 21 z 23 pozitív a malo jednu falošne pozitívnu predikciu. MobileNet zachytil všetkých 23 pozitív a mal dve falošne pozitívne predikcie.
- **Obrázky `sexual`.** Gemini zachytilo 2 z 23 pozitív. Pri niekoľkých pôvodne skontrolovaných ukážkach vrátilo platný štítok `0` (`FinishReason.STOP`). Išlo o štylizované ilustrácie s hororovými motívmi. Pri týchto príkladoch môže nezhoda súvisieť s tým, ako prompt a referenčné štítky vymedzujú sexuálny obsah. [Matice zámen pilotu](matice_zamen.md#piloty-na-spoločných-vzorkách)

## Obmedzenia výsledkov

- **Chyby Gemini.** Pôvodný kód môže zlyhané volanie API, prázdnu alebo neplatnú odpoveď započítať ako `0`. Zo súhrnov sa počet takých prípadov nedá určiť.
- **Časy.** `eval_sec` meria hodnotenie všetkých 60 položiek daným modelom v jednej kategórii. Čas Gemini zahŕňa pauzy a opakovania požiadaviek, pri ktorých sa v pôvodnom behu objavili chyby `429` a `503`. Čas textových baseline modelov zahŕňa načítanie modelu a prípadného vektorizéra. Pri CNN sa meranie začína až po načítaní váh.
- **Výber klasických modelov.** Notebooky vyberajú alias najlepšieho modelu podľa testovacieho F1. Textový TF‑IDF je počas ladenia hyperparametrov fitovaný na celej tréningovej časti pred krížovou validáciou. Obe voľby treba zohľadniť pri interpretácii výberu modelu.
- **Prerušený textový beh.** Druhá verzia zmenila súčasne prompt aj vzorkovanie na najviac 20 pozitív a 60 negatív v kategórii. Gemini pri `violence` zachytilo 6 z 20 pozitív a dosiahlo F1 0,40. Pri `sexual` sa beh prerušil pred vytvorením spoločného CSV. Samostatný vplyv zmeny promptu sa z týchto dvoch behov nedá odhadnúť. [Uložené výstupy textového notebooku](../notebooks/llm_text_analysis.ipynb)

## Ako zopakovať pôvodné porovnanie

1. Použi rovnaké vstupy v rovnakom poradí a rovnaké uložené modely. Podvzorka sa v oboch pilotoch vyberá z testovacej časti so seedom `42`. Presný výber pri opakovaní závisí od poradia vstupov.
2. Pre text spusti prvú verziu porovnania v [textovom notebooku](../notebooks/llm_text_analysis.ipynb). Pre obrázky spusti [obrazový notebook](../notebooks/vlm_picture_analysis.ipynb). Pôvodné nastavenie používa `max_test_samples=60` a kľúč `GEMINI_API_KEY` z Colab Secrets alebo premennej prostredia.
3. Obe porovnania zapisujú súhrn do `results_llm_vlm/` v pracovnom prostredí. Výsledný CSV porovnaj s pilotným CSV v `results`, pričom sleduj aj počty tried vo vypísanom klasifikačnom reporte.
