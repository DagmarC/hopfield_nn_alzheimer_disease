# [Názov práce]

[Meno Priezvisko] · [Predmet] · [Fakulta, univerzita] · 2026

## Abstrakt

_[doplniť na konci: cieľ, dáta, metódy, hlavné výsledky, záver – 150 až 250 slov]_

## Úvod

Alzheimerova choroba (AD) a frontotemporálna demencia (FTD) patria medzi najčastejšie príčiny demencie. V klinickej praxi sa ťažko rozlišujú, pretože sa prekrývajú ich príznaky aj postihnuté oblasti mozgu. Pri diagnostike pomáha magnetická rezonancia, PET alebo vyšetrenie mozgovomiechového moku. Tieto metódy sú však drahé, menej dostupné a sčasti invazívne [1]. Elektroencefalografia (EEG) je naopak lacná, neinvazívna a bežne dostupná, a preto sa skúma ako možný zdroj ukazovateľov (biomarkerov) demencie.

Pri výbere témy ma viedla zvedavosť, ako sa dá pracovať s dátami tohto typu. Jeden záznam EEG je tabuľka 19 elektród × stovky tisíc časových okamihov. Signály susedných elektród sú silno korelované a ľudí je oproti počtu možných premenných málo. Chcela som si vyskúšať, ako z takého signálu získať niekoľko zmysluplných čísel na človeka a čo sa s nimi dá ďalej robiť: raz pomocou klasickej viacrozmernej štatistiky a raz pomocou modelu neurónovej siete.

Inšpiráciou bola práca Changa [1]. Ten na tom istom verejnom datasete analyzoval EEG mikrostavy, teda krátke úseky trvajúce niekoľko desiatok milisekúnd, počas ktorých má rozloženie potenciálu na hlave takmer stály tvar. Časové vlastnosti mikrostavov (trvanie, výskyt, pokrytie) v jeho štúdii odlíšili pacientov s demenciou od zdravých ľudí a súviseli so skóre MMSE. Pacientov s AD a FTD od seba však neodlíšili. Z jeho postupu vychádzam a nadväzujem naň v dvoch častiach:

- **Časť I – analýza viacrozmerných dát** (kapitola 3). Z EEG každého človeka vypočítam parametre mikrostavov a výkon vo frekvenčných pásmach. Metódami viacrozmernej analýzy (PCA, faktorová analýza, zhluková analýza, Hotellingov test, lineárna diskriminačná funkcia, logistická regresia) potom skúmam, ktoré z nich odlišujú skupiny AD, FTD a CN.
- **Časť II – neurónové siete** (kapitola 4). Naprogramujem Hopfieldovu sieť [2], model asociatívnej pamäte, a podľa Horna a kol. [3] na nej napodobním stratu synapsií pri Alzheimerovej chorobe. Ako vzory uložené v sieti použijem aj mapy mikrostavov z časti I.

Kapitola 2 opisuje dataset a účastníkov, kapitoly 3 a 4 obe časti a kapitola 5 výsledky oboch častí spoločne diskutuje.

## Dáta

### Dataset

Analyzovala som verejne dostupný dataset OpenNeuro ds004504 (verzia 1.0.9, licencia CC0) [4, 5]. Obsahuje pokojové EEG so zatvorenými očami od 88 ľudí: 36 pacientov s Alzheimerovou chorobou (AD), 23 pacientov s frontotemporálnou demenciou (FTD) a 29 zdravých kontrol (CN). Záznamy vznikli na 2. neurologickej klinike nemocnice AHEPA v Solúne prístrojom Nihon Kohden EEG 2100. Použitých bolo 19 elektród rozmiestnených podľa systému 10–20 a vzorkovacia frekvencia 500 Hz. Ľudia počas záznamu sedeli so zatvorenými očami. Priemerná dĺžka záznamu bola 13,5 min v skupine AD, 12,0 min v skupine FTD a 13,8 min v skupine CN [4].

Pracovala som s dátami, ktoré autori datasetu už vyčistili (priečinok `derivatives`). Ich predspracovanie zahŕňalo Butterworthov pásmový filter 0,5–45 Hz, referenciu na spojené ušné elektródy A1–A2, metódu Artifact Subspace Reconstruction (okno 0,5 s, prah 17 SD) a analýzu nezávislých komponentov. Komponenty, ktoré automatický klasifikátor ICLabel označil ako artefakty očí alebo čeľuste, boli odstránené [4].

### Účastníci

**Tabuľka 1.** Charakteristika účastníkov podľa skupiny.

| | CN | AD | FTD | test | *p* |
|:--|--:|--:|--:|:--|--:|
| počet | 29 | 36 | 23 | | |
| vek, roky | 67,9 ± 5,4 | 66,4 ± 7,9 | 63,7 ± 8,2 | *F*(2, 85) = 2,22 | 0,115 |
| vek, rozsah | 57–78 | 49–79 | 44–78 | | |
| ženy, *n* (%) | 11 (37,9) | 24 (66,7) | 9 (39,1) | χ²(2) = 6,78 | 0,034 |
| MMSE | 30,0 ± 0,0 | 17,8 ± 4,5 | 22,2 ± 2,6 | *U* = 160 | < 0,001 |
| MMSE, rozsah | 30–30 | 4–23 | 18–27 | | |

*Pozn.: Hodnoty sú priemer ± smerodajná odchýlka, ak nie je uvedené inak. MMSE – Mini-Mental State Examination (0–30 bodov, nižšie skóre znamená horší kognitívny stav). Testy: vek – jednofaktorová ANOVA; pohlavie – χ² test nezávislosti; MMSE – Mann–Whitneyho test AD vs. FTD (skupina CN má konštantné skóre 30).*

Skupiny sa nelíšili vekom (ANOVA *p* = 0,115; Kruskal–Wallisov test *p* = 0,205). Predpoklad normality veku bol splnený vo všetkých skupinách (Shapiro–Wilkov test, *p* > 0,37). Líšili sa však zastúpením pohlaví (χ²(2) = 6,78; *p* = 0,034): v skupine AD bolo 67 % žien, v skupinách CN a FTD približne 38 %.

Kognitívny stav som hodnotila podľa skóre MMSE (obrázok 1). Všetky zdravé kontroly dosiahli maximum 30 bodov. Skóre MMSE preto má v tejto skupine nulový rozptyl (strop) a korelácie s ním treba interpretovať opatrne. Pacienti s AD mali nižšie skóre ako pacienti s FTD (17,8 vs. 22,2; *p* < 0,001). Smerodajná odchýlka MMSE v skupine FTD vyšla 2,6, kým popis datasetu uvádza 8,22 [4]. Pri rozsahu 18–27 bodov nie je hodnota 8,22 možná, preto ide pravdepodobne o chybu v popise.

![MMSE podľa skupiny](../figures/mmse_skupiny.png)

**Obrázok 1.** Skóre MMSE v jednotlivých skupinách. Body sú jednotliví ľudia, obdĺžnik ohraničuje medzikvartilové rozpätie a čiara v ňom je medián.

> **Dôsledok pre analýzu.** Pretože sa skupiny líšia pohlavím, zaradím pohlavie a vek do modelov ako kovariáty, rovnako ako Chang [1].

## Časť I – Analýza viacrozmerných dát

### Metódy

_[doplniť]_

### Výsledky

_[doplniť]_

## Časť II – Neurónové siete

### Metódy

_[doplniť]_

### Výsledky

_[doplniť]_

## Diskusia a záver

_[doplniť]_

## Literatúra

1. Chang, J.-W. (2025). EEG microstate differences between Alzheimer’s disease, frontotemporal dementia, and healthy controls using 4 and 7 clustering classes with a ratio approach. *Medicina*, 61(11), 1917. [https://doi.org/10.3390/medicina61111917](https://doi.org/10.3390/medicina61111917)
2. Hopfield, J. J. (1982). Neural networks and physical systems with emergent collective computational abilities. *Proceedings of the National Academy of Sciences*, 79(8), 2554–2558. [https://doi.org/10.1073/pnas.79.8.2554](https://doi.org/10.1073/pnas.79.8.2554)
3. Horn, D., Ruppin, E., Usher, M., & Herrmann, M. (1993). Neural network modeling of memory deterioration in Alzheimer’s disease. *Neural Computation*, 5(5), 736–749.
4. Miltiadous, A., Tzimourta, K. D., Afrantou, T., Ioannidis, P., Grigoriadis, N., Tsalikakis, D. G., Angelidis, P., Tsipouras, M. G., Glavas, E., Giannakeas, N., & Tzallas, A. T. (2023). A dataset of scalp EEG recordings of Alzheimer’s disease, frontotemporal dementia and healthy subjects from routine EEG. *Data*, 8(6), 95. [https://doi.org/10.3390/data8060095](https://doi.org/10.3390/data8060095)
5. Miltiadous, A. a kol. (2026). *A dataset of EEG recordings from: Alzheimer's disease, Frontotemporal dementia and Healthy subjects* (verzia 1.0.9; dataset). OpenNeuro. [https://doi.org/10.18112/openneuro.ds004504.v1.0.9](https://doi.org/10.18112/openneuro.ds004504.v1.0.9)
