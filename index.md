---
title: Detekcie nevhodného reklamného obsahu
author: Johana Kačurová
---

# Správa zo semestrálneho projektu


## Opis riešeného problému
Ako chápem problém, ktorý mám riešiť?

Predmetom problému je automatizovaná detekcia a moderovanie reklamného obsahu s cieľom odhaliť škodlivé, podvodné, zavádzajúce alebo inak nevhodné reklamy. Výzva spočíva v tom, že reklamný obsah má multimodálny charakter (text, obraz alebo ich kombinácia) a nebezpečenstvo sa neobmedzuje len na priame porušenia (explicitný text, phishing, zjavne škodlivé vizuály). Čoraz častejšie ide o nepriame, kontextové a zavádzajúce formy (napr. dark patterns, manipulatívny marketing, slovné hračky či skryté narážky), ktoré tradičné algoritmy vyhodnotia nesprávne alebo ich úplne prehliadnu.


## Kontext a aktuálny stav
Aká je aktuálna situácia a stav riešenia? Ako podobné problémy riešia iní?

V súčasnosti spracúvajú veľké reklamné a mediálne platformy (Google, Meta, TikTok) milióny inzerátov denne, kde je manuálna kontrola nereálna, a preto je oblasť Brand Safety a automatizovanej moderácie kritická.

Tradičný prístup: Mnoho systémov doposiaľ spolieha na kombináciu pevných pravidiel (blacklists), klasického strojového učenia (napr. TF-IDF matice spojené s klasifikátormi ako SVM či Random Forest) a konvolučných sietí (CNN) na obrazové dáta. Tieto metódy sú rýchle a lacné, no selhávajú pri absencii explicitných kľúčových slov alebo pri vizuálnej dvojsmyselnosti.

Moderný prístup: Súčasný vývoj smeruje k využívaniu veľkých jazykových modelov (LLM) a multimodálnych modelov (VLM), ktoré dokážu syntetizovať textový a vizuálny kontext, rozpoznať zámer tvorcu a chápať jemnú sémantiku. Ich nevýhodou je však vysoká latencia a finančná náročnosť prevádzky.

## Návrh riešenia
Ako som sa rozhodol riešiť problém?

Problém budem riešiť formou experimentálnej a porovnávacej štúdie, ktorú rozdelím do dvoch nadväzujúcich fáz:

Zimný semester (Baseline analýza): Otestujem a porovnám klasické prístupy (TF-IDF + SVM/RF pre text, predtrénované CNN pre obrázky) s modernými prístupmi (zero-shot a few-shot promptovanie LLM a VLM modelov) na existujúcich verejných datasetoch zameraných na explicitný obsah, pričom vyhodnotím základné metriky (Accuracy, Precision, Recall, F1-score).

Letný semester (Pokročilá analýza): Vytvorím vlastný štruktúrovaný testovací dataset zameraný na zložitejšie prípady – teda nepriame, zavádzajúce reklamy a dark patterns. Na tomto datasete uskutočním hĺbkovú analýzu chýb (error analysis), aby som preukázala hranice klasických metód oproti kontextovej inteligencii LLM. V prípade časovej rezervy navrhnem hybridný dvojstupňový systém na optimalizáciu nákladov a výkonu.



## Alternatívy a rozhodnutia
Aké iné spôsoby riešenia som zvažoval alebo skúšal? Prečo som sa rozhodol pre zvolené riešenie?



## Detaily riešenia
Na aké zložité alebo podstatné problémy som narazil a ako som ich riešil?



## Vyhodnotenie
Ako som sa presvedčil, že som problém skutočne vyriešil?



## Závery
Čo sa podarilo a čo nie? Čo sme pritom zistili a ako bude potrebné pokračovať ďalej?



---

Doplňajte túto správu priebežne počas celej práce na projekte (ideálne každý týždeň). Píšte stručne a jasne, akoby ste vysvetľovali, čo ste urobili, svojmu kolégovi alebo spolužiakovi. Podstatné je vaše vlastné chápanie toho, čo robíte, preto píšte vlastnými slovami bez použitia LLM na generovanie textu (môžete ich však použiť na kontrolu gramatiky).
