# Semestrálna práca

Dagmar Červenková · AVDAT · Ostravská univerzita · 2026

## Úvod

Práca sa zameriava na Alzheimerovu chorobu (AD) a frontotemporálnu demenciu (FTD), dve z najčastejších príčin demencie, ktoré sa v klinickej praxi ťažko rozlišujú. Elektroencefalografia (EEG) je lacná, neinvazívna a bežne dostupná, a preto sa skúma ako možný zdroj ukazovateľov (biomarkerov) demencie.

Hlavnou motiváciou pri výbere témy nebol samotný výskum, ale možnosť naučiť sa, ako pracovať s dátami tohto typu. Jeden záznam EEG je tabuľka **19 elektród × stovky tisíc časových okamihov**. Cieľom bolo vyskúšať si, ako z takého signálu získať niekoľko zmysluplných čísel na človeka a čo sa s nimi dá ďalej robiť: raz pomocou klasickej viacrozmernej štatistiky a raz pomocou modelu neurónovej siete.

Inšpiráciou bola práca Changa [1]. Ten na tom istom verejnom datasete analyzoval EEG mikrostavy, teda krátke úseky trvajúce niekoľko desiatok milisekúnd, počas ktorých má rozloženie potenciálu na hlave takmer stály tvar. Časové vlastnosti mikrostavov (trvanie, výskyt, pokrytie) v jeho štúdii **odlíšili pacientov s demenciou od zdravých ľudí** a súviseli so skóre **MMSE**. Pacientov s **AD a FTD od seba však neodlíšili**. Práca vychádza z jeho postupu a nadväzuje naň v dvoch častiach:

- **Časť I – analýza viacrozmerných dát** (kapitola 2) postupne vedie od EEG cez tabuľky príznakov, popisnú štatistiku a testy až k viacrozmerným metódam a modelom, ktoré rozlišujú skupiny AD, FTD a CN.
- **Časť II – neurónové siete** použije tie isté dáta v Hopfieldovej sieti [2], na ktorej sa podľa Horna a kol. [3] napodobní strata synapsií pri Alzheimerovej chorobe. Táto časť nie je súčasťou tohto dokumentu.

## Časť I – Analýza viacrozmerných dát

### Výskumné otázky a hypotézy
**Cieľ.** Cieľom časti I je zistiť, či a ako sa skupiny AD, FTD a CN líšia vo vlastnostiach EEG, ktoré sa dajú vyjadriť niekoľkými číslami na človeka. Práca si kladie štyri výskumné otázky:

1. **OT1.** Ktoré vlastnosti EEG (výkon vo frekvenčných pásmach, parametre mikrostavov) sa líšia medzi skupinami AD, FTD a CN?
2. **OT2.** Súvisia tieto vlastnosti so závažnosťou kognitívnej poruchy, meranou skóre MMSE?
3. **OT3.** Dá sa na základe vlastností EEG odlíšiť AD od CN a AD od FTD?
4. **OT4.** Aká je vnútorná štruktúra príznakov? Dajú sa zhrnúť do niekoľkých komponentov alebo faktorov a zodpovedajú prirodzené zhluky ľudí diagnózam?

Pre otázky OT1–OT3 sú vopred stanovené hypotézy podľa literatúry. Každá sa týka jednej hlavnej premennej, ktorá sa overí jedným testom. Otázka OT4 je prieskumná, preto k nej hypotéza nie je.

> #### H1 · Spomalenie EEG pri demencii `OT1`
> Pri AD sa spektrum EEG posúva k nižším frekvenciám [4], pri FTD je tento posun menší [5]. Najvyšší pomer theta/alfa sa preto očakáva v skupine AD.
>
> **H₀:** Priemerný pomer theta/alfa je vo všetkých troch skupinách rovnaký.
>
> **H₁:** Aspoň jedna skupina sa líši.
>
> **Test:** ANOVA (ak nie je splnená normalita, Kruskal–Wallisov test), potom párové porovnania · kapitola 2.6

> #### H2 · Celý spektrálny profil AD a CN `OT1`
> Spomalenie by sa nemalo prejaviť len v jednom pásme, ale v celom profile výkonu [4].
>
> **H₀:** Vektor priemerov relatívneho výkonu (delta, theta, alfa, beta) je v skupinách AD a CN rovnaký.
>
> **H₁:** Vektory priemerov sa líšia.
>
> **Test:** Hotellingov T² · kapitola 2.6

> #### H3 · Dlhší mikrostav B pri demencii `OT1`
> Na tom istom datasete mali pacienti s AD aj FTD dlhšie trvanie mikrostavu B ako zdraví [1]. Dlhšie trvanie mikrostavov A a B pri AD potvrdzuje aj metaanalýza [6].
>
> **H₀:** Priemerné trvanie mikrostavu B je vo všetkých troch skupinách rovnaké.
>
> **H₁:** Aspoň jedna skupina sa líši.
>
> **Test:** ANOVA (alebo Kruskal–Wallisov test), potom párové porovnania · kapitola 2.6

> #### H4 · Súvis mikrostavu B s MMSE `OT2`
> Dlhšie trvanie mikrostavu B súviselo s horším skóre MMSE [1]. Skupina CN sa nezaraďuje, pretože všetci jej členovia majú skóre 30.
>
> **H₀:** U pacientov (AD a FTD) medzi trvaním mikrostavu B a skóre MMSE nie je korelácia (ρ = 0).
>
> **H₁:** Korelácia existuje (ρ ≠ 0).
>
> **Test:** Spearmanov korelačný koeficient · kapitola 2.7

**Rozlíšenie skupín (OT3).** Tu nejde o test rozdielu, ale o to, ako dobre model (lineárna diskriminačná funkcia, logistická regresia) zaradí ľudí do skupín. Presnosť modelu sa porovná s jednoduchým hádaním: ak by sa všetci zaradili do väčšej skupiny, zaradenie by bolo pri AD vs. CN správne v 55 % prípadov (36 z 65) a pri AD vs. FTD v 61 % prípadov (36 z 59). Model je užitočný, len ak je jeho presnosť jasne vyššia. Presnosť sa meria krížovou validáciou, teda vždy na ľuďoch, na ktorých sa model neučil.

> **Výber testu.** Pri troch skupinách sa použije ANOVA, ak sú splnené normalita (Shapiro–Wilkov test) a zhoda rozptylov (Levenov test). Inak sa použije Kruskal–Wallisov test. Pri dvoch skupinách analogicky t-test alebo Mann–Whitneyho test. Ak je výsledok významný, skupiny sa porovnajú po dvojiciach a *p*-hodnoty sa vynásobia tromi (Bonferroniho korekcia). Hladina významnosti je α = 0,05.
>
> **Overenie:** lineárna diskriminačná funkcia · logistická regresia · krížová validácia po ľuďoch · kapitoly 2.11–2.13

### Dataset

Použitý dataset je **OpenNeuro ds004504** (verzia 1.0.9, licencia CC0) [7, 8]. Obsahuje pokojové EEG so zatvorenými očami od 88 ľudí: 36 pacientov s Alzheimerovou chorobou (AD), 23 pacientov s frontotemporálnou demenciou (FTD) a 29 zdravých kontrol (CN). Záznamy vznikli na 2. neurologickej klinike nemocnice AHEPA v Solúne prístrojom Nihon Kohden EEG 2100. Použitých bolo **19 elektród** rozmiestnených podľa systému 10–20 a **vzorkovacia frekvencia 500 Hz**. Priemerná dĺžka záznamu bola 13,5 min v skupine AD, 12,0 min v skupine FTD a 13,8 min v skupine CN [7].

V práci sa používajú dáta, ktoré autori datasetu už vyčistili a predspracovali (priečinok `derivatives`).

### Účastníci

**Cieľ.** Opísať zloženie vzorky podľa veku, skóre MMSE a pohlavia a overiť, či sa skupiny v týchto premenných líšia.

#### Popisná štatistika

**Tabuľka 1.** Vek (roky): popisná štatistika podľa skupiny.

| skupina |  *N* | priemer |   SD | 95 % IS priemeru | medián | min–max | šikmosť | špicatosť |
| :------ | ---: | ------: | ---: | :--------------: | -----: | :-----: | ------: | --------: |
| CN      |   29 |   67,90 | 5,40 |   65,84–69,95    |   67,0 |  57–78  |    0,18 |     −0,68 |
| AD      |   36 |   66,39 | 7,89 |   63,72–69,06    |   67,0 |  49–79  |   −0,07 |     −0,70 |
| FTD     |   23 |   63,65 | 8,22 |   60,10–67,21    |   64,0 |  44–78  |   −0,61 |      0,26 |

*Pozn.: SD – smerodajná odchýlka; IS – interval spoľahlivosti. Šikmosť a špicatosť blízko 0 zodpovedajú normálnemu rozdeleniu.*

> Priemerný vek je vo všetkých skupinách podobný (64–68 rokov) a priemer je blízko mediánu. Šikmosť a špicatosť sú blízko nuly, takže rozdelenie veku je približne symetrické. Najmladšia a najrozptýlenejšia je skupina FTD (SD 8,22). Jej mierne záporná šikmosť (−0,61) znamená niekoľko mladších pacientov (najmladší má 44 rokov). Intervaly spoľahlivosti priemerov sa výrazne prekrývajú.

**Tabuľka 2.** Skóre MMSE (body): popisná štatistika podľa skupiny.

| skupina |  *N* | priemer |   SD | 95 % IS priemeru | medián | min–max | šikmosť | špicatosť |
| :------ | ---: | ------: | ---: | :--------------: | -----: | :-----: | ------: | --------: |
| CN      |   29 |   30,00 | 0,00 |        –         |   30,0 |  30–30  |       – |         – |
| AD      |   36 |   17,75 | 4,50 |   16,23–19,27    |   20,0 |  4–23   |   −1,43 |      2,14 |
| FTD     |   23 |   22,17 | 2,64 |   21,03–23,32    |   22,0 |  18–27  |    0,02 |     −0,86 |

*Pozn.: MMSE – Mini-Mental State Examination, 0–30 bodov; nižšie skóre znamená horší kognitívny stav.*

> Všetky zdravé kontroly dosiahli maximum 30 bodov. Skóre je v tejto skupine konštantné, a preto sa pre ňu nedajú počítať tvarové charakteristiky ani testy. V skupine AD je priemer (17,75) nižší ako medián (20,0) a šikmosť je výrazne záporná (−1,43). Rozdelenie má teda dlhý ľavý chvost: niekoľko pacientov s veľmi nízkym skóre (4, 6 a 9 bodov) ťahá priemer nadol. Typickú hodnotu preto lepšie vystihuje medián. Skupina FTD má rozdelenie symetrické (šikmosť 0,02) a skóre v priemere o 4,4 bodu vyššie ako AD. Smerodajná odchýlka MMSE v skupine FTD vyšla 2,64, kým popis datasetu uvádza 8,22 [7].

![MMSE podľa skupiny](../figures/mmse_skupiny.png)

**Obrázok 1.** Skóre MMSE v jednotlivých skupinách. Body sú jednotliví ľudia, obdĺžnik ohraničuje medzikvartilové rozpätie a čiara v ňom je medián.

**Tabuľka 3.** Pohlavie podľa skupiny.

| skupina | ženy | muži | spolu | ženy (%) |
| :------ | ---: | ---: | ----: | -------: |
| CN      |   11 |   18 |    29 |     37,9 |
| AD      |   24 |   12 |    36 |     66,7 |
| FTD     |    9 |   14 |    23 |     39,1 |
| spolu   |   44 |   44 |    88 |     50,0 |

> V celom súbore je rovnaký počet žien a mužov (44 a 44). Skupina AD má však výrazne viac žien (67 %) ako skupiny CN a FTD (asi 38 %).

#### Porovnanie skupín

Pred porovnaním príznakov EEG je potrebné overiť, či sa skupiny líšia vekom a pohlavím.

**Tabuľka 4.** Overenie predpokladov ANOVA pre vek.

| test                                     | skupina |        štatistika |   *p* |
| :--------------------------------------- | :------ | ----------------: | ----: |
| Shapiro–Wilk (normalita)                 | CN      |       *W* = 0,969 | 0,531 |
|                                          | AD      |       *W* = 0,968 | 0,374 |
|                                          | FTD     |       *W* = 0,968 | 0,637 |
| Levene, Brown–Forsythe (zhoda rozptylov) | všetky  | *F*(2, 85) = 2,13 | 0,125 |

> Všetky *p* > 0,05. Normalita veku ani zhoda rozptylov sa teda nezamieta a predpoklady ANOVA sú splnené.

**Tabuľka 5.** Jednofaktorová ANOVA: vek podľa skupiny.

| zdroj variability |   df | súčet štvorcov | priemerný štvorec |  *F* |   *p* |    η² |
| :---------------- | ---: | -------------: | ----------------: | ---: | ----: | ----: |
| medzi skupinami   |    2 |         233,98 |            116,99 | 2,22 | 0,115 | 0,050 |
| vnútri skupín     |   85 |       4 482,46 |             52,73 |      |       |       |
| spolu             |   87 |       4 716,44 |                   |      |       |       |

> Rozdiely vo veku medzi skupinami nie sú štatisticky významné (*F*(2, 85) = 2,22; *p* = 0,115).

**Tabuľka 6.** χ² test nezávislosti: pohlavie a skupina.

| skupina | ženy pozorované | ženy očakávané | muži pozorovaní | muži očakávaní | štandardizované rezíduum (ženy) |
| :------ | --------------: | -------------: | --------------: | -------------: | ------------------------------: |
| CN      |              11 |           14,5 |              18 |           14,5 |                           −0,92 |
| AD      |              24 |           18,0 |              12 |           18,0 |                            1,41 |
| FTD     |               9 |           11,5 |              14 |           11,5 |                           −0,74 |

*Pozn.: χ²(2) = 6,78; p = 0,034; Cramérovo V = 0,28. Všetky očakávané početnosti sú väčšie ako 5.*

> Pohlavie a skupina nie sú nezávislé (*p* = 0,034) a sila vzťahu je stredná (*V* = 0,28). Podľa rezíduí k tomu najviac prispieva skupina AD: má o 6 žien viac, než by sa pri nezávislosti očakávalo (rezíduum +1,41). Žiadne rezíduum však neprekračuje ±1,96, takže ide o celkový vzor, nie o jednu výraznú bunku. Párové porovnania (Fisherov test s Bonferroniho korekciou) neboli samostatne významné (najmenšie *p* = 0,079 pre AD vs. CN).

**Tabuľka 7.** Mann–Whitneyho test: MMSE v skupinách AD a FTD.

| skupina |  *N* | medián | priemerné poradie | Shapiro–Wilk *p* |
| :------ | ---: | -----: | ----------------: | ---------------: |
| AD      |   36 |   20,0 |             22,96 |          < 0,001 |
| FTD     |   23 |   22,0 |             41,02 |            0,189 |

*Pozn.: U = 160,5; z = −4,00; p < 0,001; veľkosť účinku r = 0,52. Skupina CN nie je v teste, lebo má konštantné skóre 30.*

> Skóre MMSE v skupine AD nemá normálne rozdelenie (Shapiro–Wilk *p* < 0,001), preto sa použil neparametrický test. Pacienti s AD majú významne nižšie skóre MMSE ako pacienti s FTD (*U* = 160,5; *p* < 0,001). Veľkosť účinku je veľká (*r* = 0,52). Skupina AD je teda v datasete kognitívne viac postihnutá.

> **Záver.** Skupiny sa nelíšia vekom, ale líšia sa pohlavím: v skupine AD je viac žien. Ak by sa EEG žien a mužov líšilo, rozdiel medzi AD a ostatnými skupinami by mohol byť čiastočne spôsobený pohlavím, nie chorobou. Preto sa pohlavie (a pre istotu aj vek, ktorý EEG prirodzene ovplyvňuje) pridá do logistickej regresie ako ďalšie premenné. Model tak odhadne vplyv EEG pri rovnakom pohlaví a veku (kapitola 2.12).

### Príprava dát a tvorba tabuliek príznakov

**Cieľ.** Z vyčistených záznamov EEG vytvoriť tabuľku, v ktorej má každý účastník jeden riadok a stĺpce sú číselné príznaky (výkon v pásmach, priemery v oblastiach, parametre mikrostavov). Výsledkom je jedna tabuľka príznakov, s ktorou sa pracuje vo všetkých ďalších krokoch.

#### Epochy a vyradenie zlých úsekov

**Vstupné dáta.** Vstupom sú vyčistené záznamy, ktoré sú súčasťou datasetu. Jeden záznam je matica 19 kanálov × počet vzoriek; prístroj meria 500-krát za sekundu. Napríklad záznam sub-001 trvá 599,8 s, takže má $19 \times 299\,900$ hodnôt.

**Rozdelenie na epochy.** Záznam sa rozdelí na epochy dĺžky 4 s, teda $4 \cdot 500 = 2000$ vzoriek. Každá ďalšia epocha začína o 2 s neskôr (prekryv 50 %):

```text
epocha 1:  0 ──── 4 s
epocha 2:      2 ──── 6 s
epocha 3:          4 ──── 8 s
```

Vďaka prekryvu vznikne z rovnakého záznamu takmer dvakrát viac epoch. Pre záznam dĺžky $T$ sekúnd je počet epoch $\lfloor (T-4)/2 \rfloor + 1$; pre sub-001 je to $\lfloor (599{,}8-4)/2 \rfloor + 1 = 298$.

**Strihy v zázname.** Pri čistení autori datasetu vystrihli zlé úseky a zvyšné časti spojili. Miesto spojenia je v zázname označené značkou *boundary* a signál na ňom skočí, čo by v spektre vyzeralo ako falošný výkon. Preto sa vynechá každá epocha, ktorá cez strih prechádza. Napríklad sub-003 má strih v 33. sekunde, takže vypadli epochy 30–34 s a 32–36 s a z pôvodných 152 epoch zostalo 150:

```text
epocha 28–32 s  ✔
epocha 30–34 s  ✘  (strih v 33. s)
epocha 32–36 s  ✘  (strih v 33. s)
epocha 34–38 s  ✔
```

Strihy má 73 z 88 účastníkov, spolu 512 strihov; kvôli nim vypadlo 1 182 epoch.

**Rozkmit a prah.** V každej epoche sa pre každý kanál vypočíta rozkmit (max − min), teda o koľko signál „vyskočil", a z 19 kanálov sa vezme ten najväčší. Každá epocha tak má jedno číslo. Žmurknutie, pohyb alebo uvoľnená elektróda ho prudko zvýšia.

Pevný prah (napr. 100–150 µV) sa pre tento dataset nehodí, lebo bežný rozkmit je okolo 180 µV a vyradil by väčšinu dát. Prah sa preto určí pre každého účastníka zvlášť:

$$
\text{prah} = \text{medián} + 3 \cdot \text{MAD}, \qquad
\text{MAD} = 1{,}4826 \cdot \text{medián}\,\bigl|x_i - \text{medián}\bigr| .
$$

MAD je medián odchýlok od mediánu, teda miera rozptylu, ktorú neovplyvnia extrémne hodnoty; konštanta 1,4826 ho robí porovnateľným so smerodajnou odchýlkou. Pre sub-001 vyšiel medián 164,1 µV, MAD 24,6 µV a prah $164{,}1 + 3 \cdot 24{,}6 = 237{,}9$ µV, takže sa vyradí 6 z 298 epoch (Obrázok 2).

![Rozkmit epoch a prah pre sub-001](../figures/rozkmit_sub001.png)

**Obrázok 2.** Rozdelenie najväčšieho rozkmitu v epochách pre účastníka sub-001. Čierna čiara je medián, červená prerušovaná čiara je prah; epochy vpravo od nej sa vyradia.

Všetky nastavenia prípravy epoch zhŕňa Tabuľka 8.

**Tabuľka 8.** Nastavenia prípravy epoch

| Krok             | Nastavenie                                              | Dôvod                                                    |
| ---------------- | ------------------------------------------------------- | -------------------------------------------------------- |
| Vstup            | vyčistené záznamy, 19 kanálov, 500 Hz, referencia A1–A2 | ASR a ICA už odstránili väčšinu artefaktov               |
| Dĺžka epochy     | 4 s (2 000 vzoriek)                                     | rozlíšenie spektra 0,25 Hz, postačuje aj pre pásmo delta |
| Prekryv          | 2 s (50 %)                                              | takmer dvakrát viac epoch, stabilnejší priemer výkonu    |
| Strihy v zázname | epochy cez značku *boundary* vynechané                  | na mieste strihu signál skočí                            |
| Prah vyradenia   | medián + 3·MAD rozkmitu, pre každého zvlášť             | amplitúda sa medzi ľuďmi líši                            |

**Výsledok po účastníkoch.** Pre každého účastníka sa zaznamenala dĺžka záznamu, počet epoch, prah a počet vyradených a ponechaných epoch. Tabuľka 9 ukazuje prvých päť účastníkov a tých, ktorí sa najviac odlišujú.

**Tabuľka 9.** Epochy a prah pre vybraných účastníkov

| Účastník | Skupina | Dĺžka (min) | Epochy pred | Prah (µV) | Vyradené | Vyradené (%) | Ponechané |
| -------- | ------- | ----------: | ----------: | --------: | -------: | -----------: | --------: |
| sub-001  | AD      |        10,0 |         298 |     237,9 |        6 |          2,0 |       292 |
| sub-002  | AD      |        13,2 |         395 |     246,4 |        7 |          1,8 |       388 |
| sub-003  | AD      |         5,1 |         150 |     223,3 |        0 |          0,0 |       150 |
| sub-004  | AD      |        11,8 |         349 |     266,7 |        9 |          2,6 |       340 |
| sub-005  | AD      |        13,4 |         401 |     265,5 |       25 |          6,2 |       376 |
| ⋮        |         |             |             |           |          |              |           |
| sub-026  | AD      |        15,0 |         410 |     415,4 |       22 |          5,4 |       388 |
| sub-070  | FTD     |         8,0 |         238 |     237,8 |        0 |          0,0 |       238 |
| sub-086  | FTD     |         9,6 |         178 |     981,3 |        0 |          0,0 |       178 |

*Pozn.: „Epochy pred" sú epochy po vynechaní strihov, ale pred vyradením podľa prahu. Medián prahu cez všetkých 88 účastníkov je 270,9 µV (rozsah 221,5–981,3 µV).*

> Prah väčšiny účastníkov leží medzi 220 a 300 µV a vyradených je zvyčajne len niekoľko epoch. Výrazne sa odlišuje sub-086 (FTD), ktorý má celkovo oveľa silnejší signál, a preto aj prah 981,3 µV; pri absolútnom výkone je potrebné sledovať ho ako možnú odľahlú hodnotu. Najkratší záznam má sub-003 (5,1 min), no aj 150 epoch postačuje na stabilný odhad spektra.

**Súhrn po skupinách.** Tabuľka 10 zhŕňa dĺžku záznamov a počty epoch v jednotlivých skupinách. Rozdiely medzi skupinami sa overili Kruskalovým–Wallisovým testom, lebo počty epoch nie sú normálne rozdelené.

**Tabuľka 10.** Dĺžka záznamov a počet epoch podľa skupín (priemer ± SD)

| Skupina |    N | Dĺžka záznamu (min) | Epochy pred vyradením | Vyradené (%) | Ponechané epochy | Ponechané (min–max) |
| ------- | ---: | ------------------: | --------------------: | -----------: | ---------------: | ------------------: |
| CN      |   29 |          13,9 ± 1,1 |          398,4 ± 36,3 |    4,3 ± 3,8 |     381,7 ± 40,1 |             260–438 |
| AD      |   36 |          13,5 ± 2,7 |          390,5 ± 80,9 |    3,7 ± 2,9 |     375,6 ± 78,1 |             150–618 |
| FTD     |   23 |          12,0 ± 2,4 |          347,5 ± 75,7 |    2,9 ± 2,0 |     336,5 ± 69,4 |             178–453 |

*Pozn.: Spolu 33 606 epoch po vynechaní strihov, podľa prahu vyradených 1 273 (3,8 %), ponechaných 32 333.*

**Porovnanie skupín.** Pre každú premennú z Tabuľky 10 sa testuje:

- H₀: rozdelenie premennej je vo všetkých troch skupinách rovnaké,
- H₁: aspoň jedna skupina sa líši.

**Tabuľka 11.** Kruskalov–Wallisov test pre dĺžku záznamu a počty epoch

| Premenná            |           CN |           AD |          FTD | H(2) |         p |   ε² |
| ------------------- | -----------: | -----------: | -----------: | ---: | --------: | ---: |
| Dĺžka záznamu (min) | 13,58 (51,1) | 13,67 (47,2) | 11,65 (31,9) | 7,93 | **0,019** | 0,09 |
| Vyradené (%)        |  3,10 (47,2) |  3,11 (45,5) |  3,44 (39,5) | 1,27 |     0,530 | 0,01 |
| Ponechané epochy    |   384 (50,2) |   381 (46,8) |   329 (33,7) | 5,81 |     0,055 | 0,07 |

*Pozn.: V bunkách skupín je medián a v zátvorke priemerné poradie (priemer poradí v skupine, keď sa všetkých 88 hodnôt zoradí od najmenšej po najväčšiu). ε² = H / (n − 1) je veľkosť efektu (≈ 0,01 malý, 0,06 stredný, 0,14 veľký).*

**Tabuľka 12.** Post-hoc porovnanie dĺžky záznamu (Mann–Whitney, Bonferroniho korekcia)

| Dvojica  |     U |     p | p (Bonferroni) |
| -------- | ----: | ----: | -------------: |
| CN – AD  | 564,0 | 0,584 |          1,000 |
| CN – FTD | 483,0 | 0,006 |      **0,018** |
| AD – FTD | 554,0 | 0,030 |          0,090 |

*Pozn.: Bonferroniho korekcia násobí p počtom porovnaní (3).*

> Podiel vyradených epoch sa medzi skupinami nelíši (H(2) = 1,27, p = 0,530, ε² = 0,01), H₀ sa nezamieta, takže čistenie nezvýhodňuje žiadnu skupinu. Dĺžka záznamu sa medzi skupinami líši (H(2) = 7,93, p = 0,019) so stredným efektom (ε² = 0,09); H₀ sa zamieta. Post-hoc test ukázal, že rozdiel je medzi CN a FTD (p = 0,018 po korekcii): záznamy FTD sú kratšie (medián 11,7 oproti 13,6 min). Rozdiel AD – FTD po korekcii nie je významný (p = 0,090). Počet ponechaných epoch je v skupine FTD tiež nižší, rozdiel je však len na hranici významnosti (p = 0,055). Príznaky sú priemery cez epochy, takže kratší záznam znižuje len presnosť odhadu, nie veľkosť hodnôt.

> **Záver.** Po rozdelení na 4-sekundové epochy, vynechaní strihov a vyradení zlých úsekov zostalo 32 333 epoch. Každý účastník má aspoň 150 epoch a podiel vyradených sa medzi skupinami nelíši, takže dáta sú pripravené na výpočet výkonu vo frekvenčných pásmach.

#### Výkon vo frekvenčných pásmach

Signál EEG, ktorý na obrazovke vyzerá ako jedna kľukatá čiara, je v skutočnosti súčtom mnohých vĺn s rôznou rýchlosťou. Rýchlosť vlny udáva **frekvencia**, teda počet kmitov za sekundu (Hz). **Výkon** v určitom frekvenčnom pásme hovorí, aké silné sú vlny s danou rýchlosťou; počíta sa ako druhá mocnina amplitúdy, preto má jednotku µV². Rozklad signálu na frekvencie umožňuje Fourierova transformácia.

Frekvencie sa v EEG tradične delia do piatich pásiem. Každé pásmo prevláda v inom stave mozgu (Tabuľka 13).

**Tabuľka 13.** Frekvenčné pásma EEG

| Pásmo     | Približný rozsah | Kedy prevláda                                                    | Typická zmena pri Alzheimerovej chorobe         |
| --------- | ---------------- | ---------------------------------------------------------------- | ----------------------------------------------- |
| delta (δ) | do 4 Hz          | hlboký spánok; v bdelom stave dospelého len málo                 | zvýšenie                                        |
| theta (θ) | 4–8 Hz           | ospalosť, uvoľnenie                                              | zvýšenie                                        |
| alfa (α)  | 8–12 Hz          | pokojná bdelosť so zatvorenými očami, najmä v zadnej časti hlavy | zníženie, vrchol sa posúva k nižším frekvenciám |
| beta (β)  | 12–25 Hz         | aktívne myslenie, pozornosť                                      | zníženie                                        |
| gama (γ)  | nad 25 Hz        | spracovanie informácií; slabý signál, ľahko ho rušia svaly       | nejednoznačná                                   |

Pri zdravom človeku v pokoji so zatvorenými očami je najvýraznejší rytmus alfa okolo 10 Hz nad zadnou časťou hlavy. Pri Alzheimerovej chorobe sa výkon presúva z rýchlych pásiem (alfa, beta) do pomalých (delta, theta); tento jav sa nazýva **spomalenie EEG** a patrí k najčastejšie opísaným zmenám EEG pri demencii [4]. Pri frontotemporálnej demencii je EEG často bližšie k normálu a spomalenie je menej výrazné [5]. Preto sa dá očakávať, že výkon v pásmach bude dobre odlišovať pacientov od zdravých ľudí, ale horšie AD od FTD.

**Absolútny a relatívny výkon.** Výkon v pásme sa dá vyjadriť dvoma spôsobmi:

- **absolútny výkon** (µV²) udáva, aké silné sú vlny v danom pásme. Závisí však aj od vecí, ktoré nesúvisia s mozgom, napríklad od hrúbky lebky alebo kontaktu elektródy, preto sa medzi ľuďmi veľmi líši,
- **relatívny výkon** udáva, akú časť celkového výkonu tvorí dané pásmo. Ak je u niekoho celý signál slabší, klesnú všetky pásma rovnako a podiel sa nezmení; relatívny výkon tak porovnáva *rozloženie* výkonu medzi pásma.

Napríklad u účastníka sub-037 je na kanáli O1 absolútny výkon alfa 150,3 µV² a výkon všetkých pásiem spolu 604,8 µV², relatívny výkon alfa je teda 150,3 / 604,8 = 24,9 %. Relatívne výkony piatich pásiem dávajú spolu 100 %, preto v teste H2 vystupujú len štyri z nich. Obe veličiny sa počítajú pre každý kanál a každé pásmo.

**Prečo epocha 4 s.** Fourierova transformácia porovnáva signál len so vzorovými vlnami, ktoré sa do epochy zmestia celé – jedenkrát, dvakrát, trikrát atď., nikdy nie napríklad 1,5-krát. Spektrum preto obsahuje len frekvencie

$$
f_k = \frac{k}{T}, \qquad k = 0, 1, 2, \dots
$$

kde $k$ je počet celých vĺn v epoche a $T$ je dĺžka epochy. Susedné frekvencie sú od seba vzdialené o $\Delta f = 1/T$. V epoche dĺžky 1 s sa medzi 1 Hz (1 vlna) a 2 Hz (2 vlny) nenachádza žiadna ďalšia frekvencia, pretože 1,5 vlny nie je celý počet. V epoche dĺžky 4 s zodpovedá 1 Hz štyrom vlnám a 2 Hz ôsmim vlnám, takže medzi nimi pribudnú frekvencie 1,25 Hz (5 vĺn), 1,5 Hz (6 vĺn) a 1,75 Hz (7 vĺn) (Obrázok 3).

![Celé vlny v epoche dĺžky 1 s a 4 s](../figures/cele_vlny.png)

**Obrázok 3.** Frekvencie medzi 1 a 2 Hz, ktoré sa dajú určiť z epochy dĺžky 1 s (vľavo) a 4 s (vpravo). Spektrum obsahuje len frekvencie, ktorých vlna sa do epochy zmestí celá; vlna 1,5 Hz sa do 1 s epochy zmestí 1,5-krát, preto v jej spektre chýba.

Vplyv dĺžky epochy na počet frekvenčných bodov a počet epoch zhŕňa Tabuľka 14.

**Tabuľka 14.** Krok spektra a počet bodov v pásmach pri rôznej dĺžke epochy

| Dĺžka epochy T | Krok Δf = 1/T | Body v delte (1–4 Hz) | Body v alfe (8–12 Hz) | Celé vlny 1 Hz v epoche | Počet epoch* |
|---|---:|---:|---:|---:|---:|
| 1 s | 1 Hz | 3 | 4 | 1 | ≈ 1 559 |
| 2 s | 0,5 Hz | 6 | 8 | 2 | ≈ 779 |
| **4 s** | **0,25 Hz** | **12** | **16** | **4** | **≈ 389** |
| 8 s | 0,125 Hz | 24 | 32 | 8 | ≈ 194 |

*Pozn.: \*Pre záznam dĺžky 13 min (780 s) s prekryvom 50 %: (780 − T) / (T/2) + 1. Počet bodov v pásme = šírka pásma / Δf. Horná hranica spektra je podľa Shannonovej–Nyquistovej vety $f_s/2 = 250$ Hz, čo s rezervou pokrýva použitý rozsah do 45 Hz.*

> Dvojnásobne dlhšia epocha dáva dvojnásobne hustejšie body v spektre, ale približne o polovicu menej epoch na spriemerovanie. Epocha 4 s je kompromisom: pásma delta a alfa obsahujú 12 a 16 bodov, do epochy sa zmestia 4 celé vlny najpomalšej použitej frekvencie 1 Hz a na spriemerovanie zostáva takmer 400 epoch (Obrázok 4).

![Hustota frekvenčných bodov pri rôznej dĺžke epochy](../figures/hustota_bodov.png)

**Obrázok 4.** Frekvencie, pre ktoré sa vypočíta výkon, pri dĺžke epochy 1, 2, 4 a 8 s. Každá bodka je jedna frekvencia, farba označuje pásmo; vpravo je počet bodov v pásmach delta a alfa a približný počet epoch pre 13-minútový záznam s prekryvom 50 %. Dlhšia epocha dáva hustejšie body, ale menej epoch; použitá dĺžka 4 s (orámovaná) je kompromisom medzi oboma.

**Postup výpočtu.** Výkon sa počíta pre každého účastníka a každý kanál zvlášť v štyroch krokoch:

1. **spektrum každej epochy** – pomocou Fourierovej transformácie sa pre každú 4-sekundovú epochu vypočíta spektrálna hustota výkonu (PSD), teda aký silný je signál pri jednotlivých frekvenciách 0; 0,25; 0,5; … Hz. Okraje epochy sa pred výpočtom zjemnia Hannovým oknom, aby ostrý rez na začiatku a na konci epochy nevytvoril falošný výkon,
2. **priemer cez epochy** – pre každú frekvenciu zvlášť sa hodnoty PSD zo všetkých ponechaných epoch spriemerujú (Welchova metóda). Spektrum jednej epochy je veľmi rozkolísané, priemer je hladký (Obrázok 6),
3. **absolútny výkon pásma** – hodnoty priemerného spektra, ktoré padnú do pásma, sa sčítajú a vynásobia krokom $\Delta f = 0{,}25$ Hz; výsledok je plocha pod spektrom v danom pásme v µV²,
4. **relatívny výkon pásma** – absolútny výkon pásma sa vydelí celkovým výkonom v rozsahu 1–45 Hz.

$$
P_{\text{pásmo}} = \sum_{f_1 \le f < f_2} \bar P(f)\,\Delta f, \qquad
P_{\text{rel}} = \frac{P_{\text{pásmo}}}{P_{1\text{–}45}}
$$

Celý postup pre jedného účastníka a jeden kanál zhŕňa nasledujúca schéma:

```text
292 epoch × 2 000 vzoriek                  (sub-001, kanál O1)
   │  ① spektrum každej epochy (Fourierova transformácia, Hannovo okno)
   ▼
292 spektier, každé s krokom 0,25 Hz
   │  ② priemer cez epochy pre každú frekvenciu (Welch)
   ▼
1 priemerné spektrum                       (Obrázok 6 vpravo)
   │  ③ súčet bodov v pásme × 0,25 Hz    ④ podiel z výkonu 1–45 Hz
   ▼
5 absolútnych a 5 relatívnych výkonov      (delta, theta, alfa, beta, gama)
   │  zopakované pre 19 kanálov a 88 účastníkov
   ▼
2 tabuľky s 88 riadkami a 95 stĺpcami
```

**Príklad výpočtu** (účastník sub-001, kanál O1, pásmo beta 12–25 Hz).

*Krok ① – Hannovo okno a spektrum jednej epochy.* Epocha má 2 000 vzoriek $x[n]$, $n = 0, \dots, 1999$. Najprv sa od nich odčíta ich priemer (8,86 µV) a potom sa každá vzorka vynásobí hodnotou Hannovho okna

$$
w[n] = 0{,}5 - 0{,}5 \cos\!\left(\frac{2\pi n}{N}\right),
$$

ktoré je na začiatku a na konci epochy 0 a v jej strede 1. Pre prvú epochu:

| Vzorka n | 0 | 250 | 500 | 1 000 | 1 500 | 1 750 | 1 999 |
|---|---:|---:|---:|---:|---:|---:|---:|
| Čas v epoche (s) | 0 | 0,5 | 1,0 | 2,0 | 3,0 | 3,5 | 4,0 |
| Signál $x[n]$ (µV) | −22,97 | 22,99 | −16,36 | −82,67 | 74,78 | 50,65 | −26,83 |
| Okno $w[n]$ | 0 | 0,146 | 0,5 | 1 | 0,5 | 0,146 | 0 |
| $x[n] \cdot w[n]$ (µV) | 0 | 3,37 | −8,18 | −82,67 | 37,39 | 7,42 | 0 |

V strede epochy (2 s) zostáva signál nezmenený, ku krajom sa postupne stíši až na 0. Začiatok aj koniec epochy sú tak nulové a ostrý rez nevytvorí v spektre falošný výkon (Obrázok 5). Z takto upraveného signálu sa Fourierovou transformáciou vypočíta spektrum epochy. To sa zopakuje pre všetkých 292 epoch.

![Hannovo okno](../figures/hannovo_okno.png)

**Obrázok 5.** Účinok Hannovho okna na umelom signáli (silná vlna 10 Hz a slabá vlna 17 Hz). ① Fourierova transformácia považuje epochu za opakujúcu sa, takže na jej hranici vzniká skok. ② Vynásobenie Hannovým oknom stíši okraje epochy na nulu a skok odstráni. ③ Bez okna sa výkon silnej vlny „rozleje" do všetkých frekvencií a prekryje slabú vlnu; s oknom zostanú obe vlny ako ostré vrcholy.

*Krok ② – priemer cez epochy pri jednej frekvencii (20 Hz).* Každá z 292 epoch má pri 20 Hz inú hodnotu PSD; ich priemer je výška priemerného spektra pri 20 Hz:

| Epocha | 1 | 2 | 3 | 4 | 5 | … | 291 | 292 | **Priemer** |
|---|---:|---:|---:|---:|---:|:-:|---:|---:|---:|
| Začiatok epochy (s) | 0 | 2 | 4 | 6 | 8 | … | 592 | 594 | |
| PSD pri 20 Hz (µV²/Hz) | 1,18 | 0,84 | 0,33 | 0,01 | 0,53 | … | 0,10 | 0,05 | **0,66** |

$$
\bar P(20\ \text{Hz}) = \frac{1{,}18 + 0{,}84 + 0{,}33 + \dots + 0{,}05}{292} = \frac{192{,}77}{292} = 0{,}66\ \mu\text{V}^2/\text{Hz}
$$

*Krok ③ – absolútny výkon pásma beta.* Pásmo 12–25 Hz obsahuje $(25-12)/0{,}25 = 52$ frekvenčných bodov. Pre každý bod sa priemerná PSD vynásobí krokom 0,25 Hz a výsledky sa sčítajú:

| Frekvencia (Hz) | 12,00 | 12,25 | 12,50 | 12,75 | … | 20,00 | … | 24,50 | 24,75 | **Súčet** |
|---|---:|---:|---:|---:|:-:|---:|:-:|---:|---:|---:|
| Priemerná PSD (µV²/Hz) | 1,642 | 1,503 | 1,472 | 1,442 | … | 0,660 | … | 0,470 | 0,454 | 43,24 |
| PSD × 0,25 Hz (µV²) | 0,411 | 0,376 | 0,368 | 0,360 | … | 0,165 | … | 0,118 | 0,114 | **10,81** |

$$
P_{\text{beta}} = (1{,}642 + 1{,}503 + \dots + 0{,}454) \cdot 0{,}25 = 43{,}24 \cdot 0{,}25 = 10{,}8\ \mu\text{V}^2
$$

*Krok ④ – relatívny výkon pásma beta.* Rovnakým spôsobom sa sčíta všetkých 176 bodov v rozsahu 1–45 Hz, čo dáva celkový výkon 425,6 µV². Relatívny výkon beta je

$$
P_{\text{rel,beta}} = \frac{10{,}8}{425{,}6} = 0{,}025 = 2{,}5\ \%
$$

Obe hodnoty, 10,8 µV² a 2,5 %, sú uvedené pre sub-001 v stĺpci Beta v Tabuľke 15.

![Spektrum jednej epochy a priemer zo všetkých epoch](../figures/psd_ukazka.png)

**Obrázok 6.** Spektrum účastníka sub-001 (skupina AD), kanál O1: vľavo z jednej 4-sekundovej epochy, vpravo priemer z 292 ponechaných epoch. Farebné pásy vyznačujú pásma delta až gama; úsek pod 1 Hz (drift) nie je do výpočtu zahrnutý. Os y je logaritmická. Výkon je sústredený v pásme delta a alfa vrchol takmer chýba, čo zodpovedá spomaleniu EEG pri Alzheimerovej chorobe.

**Tabuľka príznakov výkonu.** Pre každého účastníka sa získa 19 kanálov × 5 pásiem = 95 hodnôt absolútneho a 95 hodnôt relatívneho výkonu. Výsledkom sú dve tabuľky s 88 riadkami (účastníci); stĺpce sú pomenované podľa kanála a pásma, napríklad `O1_alfa`. Tabuľka 15 ukazuje výrez pre kanál O1 u dvoch účastníkov z každej skupiny.

**Tabuľka 15.** Výkon v pásmach na kanáli O1 pre vybraných účastníkov, absolútny v µV² (v zátvorke relatívny v %)

| Účastník | Skupina | Delta | Theta | Alfa | Beta | Gama |
|---|---|---:|---:|---:|---:|---:|
| sub-001 | AD | 351,4 (82,6) | 45,4 (10,7) | 11,2 (2,6) | 10,8 (2,5) | 6,8 (1,6) |
| sub-002 | AD | 308,8 (71,9) | 44,2 (10,3) | 59,8 (13,9) | 13,3 (3,1) | 3,5 (0,8) |
| sub-037 | CN | 369,9 (61,2) | 61,3 (10,1) | 150,3 (24,9) | 17,0 (2,8) | 6,3 (1,0) |
| sub-038 | CN | 298,9 (76,2) | 37,0 (9,4) | 36,1 (9,2) | 15,6 (4,0) | 4,7 (1,2) |
| sub-066 | FTD | 368,1 (75,3) | 71,9 (14,7) | 31,6 (6,5) | 12,6 (2,6) | 4,6 (0,9) |
| sub-067 | FTD | 371,9 (79,9) | 41,7 (9,0) | 19,0 (4,1) | 25,7 (5,5) | 7,3 (1,6) |

*Pozn.: Relatívne výkony piatich pásiem dávajú v každom riadku spolu 100 %. Celé tabuľky obsahujú 95 stĺpcov pre všetkých 19 kanálov.*

> Výkon v pásme delta je u všetkých šiestich účastníkov podobný (približne 300–370 µV²), výrazne sa však líši výkon v pásme alfa: zdravý účastník sub-037 má na kanáli O1 alfu 150,3 µV² (24,9 %), kým pacient s AD sub-001 len 11,2 µV² (2,6 %). Ide len o ukážku; či sa skupiny skutočne líšia, overujú až testy v ďalšej časti.

> **Záver.** Pre každého účastníka bol vypočítaný absolútny a relatívny výkon v piatich pásmach na 19 kanáloch, spolu 2 × 95 príznakov. Pásmo delta začína od 1 Hz, aby výsledky neskresľoval pomalý drift. Keďže 95 príznakov je na 88 účastníkov priveľa, v ďalšom kroku sa kanály spriemerujú do oblastí hlavy.

#### Priemery v oblastiach

**Cieľ:** zlúčiť 19 elektród do 5 oblastí hlavy a znížiť počet príznakov výkonu z 95 na 25.

Tabuľka výkonu po elektródach má 95 stĺpcov (19 elektród × 5 pásiem), no k dispozícii je len 88 účastníkov. Príznakov by bolo viac ako ľudí, čo sťažuje testovanie aj neskoršie metódy (PCA, LDF). Susedné elektródy navyše merajú takmer to isté: relatívny výkon alfa na O1 a O2 má koreláciu r = 0,94 a theta na F3 a F4 r = 0,95. Preto sa elektródy zlúčia do oblastí a hodnota oblasti sa vypočíta ako priemer jej elektród.

**Tabuľka 16.** Rozdelenie elektród do oblastí hlavy

| Oblasť | Elektródy | Počet |
|:--|:--|--:|
| čelná | Fp1, Fp2, F7, F3, Fz, F4, F8 | 7 |
| centrálna | C3, Cz, C4 | 3 |
| spánková | T3, T4, T5, T6 | 4 |
| temenná | P3, Pz, P4 | 3 |
| tylová | O1, O2 | 2 |
| **spolu** | | **19** |

*Pozn.: Rozdelenie zodpovedá písmenám v názvoch elektród systému 10–20 (F = frontal, C = central, T = temporal, P = parietal, O = occipital).*

Výpočet je pre každé pásmo rovnaký, napríklad:

$$
\text{tylová\_alfa} = \frac{\text{O1\_alfa} + \text{O2\_alfa}}{2}
$$

![Obrázok 7](../figures/oblasti_hlavy.png)

**Obrázok 7.** Rozmiestnenie 19 elektród a ich rozdelenie do piatich oblastí

Výsledkom sú dve tabuľky s rozmerom 88 × 25 (5 oblastí × 5 pásiem): jedna pre absolútny výkon (`oblasti_abs.csv`) a jedna pre relatívny (`oblasti_rel.csv`). Relatívne hodnoty v každej oblasti dávajú spolu stále 100 %, lebo priemer podielov, ktoré sa sčítajú na 1, sa tiež sčíta na 1.

**Tabuľka 17.** Výkon v tylovej oblasti pre šesť účastníkov, absolútny v µV² (relatívny v %)

| Účastník | Skupina | delta | theta | alfa | beta | gama |
|:--|:--|--:|--:|--:|--:|--:|
| sub-001 | AD | 352,5 (82,8) | 45,7 (10,7) | 11,2 (2,6) | 10,6 (2,5) | 5,9 (1,4) |
| sub-002 | AD | 308,3 (72,6) | 43,7 (10,3) | 56,6 (13,3) | 12,9 (3,0) | 3,4 (0,8) |
| sub-037 | CN | 368,9 (62,6) | 59,1 (10,0) | 139,0 (23,6) | 16,7 (2,8) | 5,7 (1,0) |
| sub-038 | CN | 303,6 (74,7) | 38,2 (9,4) | 43,9 (10,8) | 16,2 (4,0) | 4,7 (1,2) |
| sub-066 | FTD | 364,2 (76,3) | 66,3 (13,9) | 30,3 (6,3) | 12,2 (2,5) | 4,6 (1,0) |
| sub-067 | FTD | 354,2 (79,7) | 39,6 (8,9) | 18,7 (4,2) | 24,7 (5,6) | 7,4 (1,7) |

*Pozn.: Hodnota oblasti je priemer elektród O1 a O2. Relatívne hodnoty v riadku dávajú spolu 100 % (rozdiely sú spôsobené zaokrúhlením).*

> Hodnoty tylovej oblasti sú blízke hodnotám samotnej elektródy O1 (Tabuľka 15), napríklad alfa u sub-037 je 139,0 µV² v oblasti oproti 150,3 µV² na O1. Zlúčenie teda zachováva informáciu a odstraňuje opakovanie. Aj na šiestich ľuďoch je vidieť rozdiel v tylovej alfe: kontrolná osoba sub-037 má 23,6 %, osoba s AD sub-001 len 2,6 %. Či ide o systematický rozdiel medzi skupinami, sa overí testami v ďalších kapitolách.
>
> Vzdialené elektródy sa však líšia viac (O1 a Fp1 v alfe r = 0,67). Preto sa nepočíta jeden priemer za celú hlavu, ale päť oblastí, ktoré zachovajú rozdiel medzi prednou a zadnou časťou hlavy.

> **Záver.** Výkon z 19 elektród bol zlúčený do 5 oblastí. Pre každého z 88 účastníkov vzniklo 25 príznakov absolútneho a 25 príznakov relatívneho výkonu (namiesto 95 a 95). Tieto tabuľky sa používajú v ďalšej analýze.

#### Mikrostavy

**Cieľ:** z EEG každého účastníka vypočítať, ako dlho a ako často sa na hlave objavujú štyri typické rozloženia napätia (mikrostavy A, B, C, D).

V každom okamihu má 19 elektród 19 hodnôt napätia. Ak sa tieto hodnoty zakreslia na miesta elektród a farby medzi nimi sa dopočítajú, vznikne **mapa**, teda obrázok rozloženia napätia na hlave. Mapa sa v čase nemení plynulo. Niekoľko desiatok milisekúnd má takmer rovnaký tvar, potom sa rýchlo prepne na iný tvar. Úsek so stálym tvarom mapy sa nazýva **mikrostav** [1, 6].

Ako sa z jedného okamihu záznamu stane mapa, ukazuje Obrázok 8 na skutočných dátach (sub-037, okamih 60,420 s):

1. V jednom okamihu sa odčíta napätie na všetkých 19 elektródach.
2. Od každej hodnoty sa odčíta ich priemer (tu +2,0 µV). Mapa tak nezávisí od referenčnej elektródy, dôležitý je len jej tvar.
3. Hodnoty sa zakreslia na hlavu a farby medzi elektródami sa dopočítajú (interpolácia).
4. Vypočíta sa **GFP** (Global Field Power), teda „sila“ mapy. Je to smerodajná odchýlka 19 hodnôt v danom okamihu:

$$
\text{GFP}(t) = \sqrt{\frac{1}{19}\sum_{i=1}^{19}\big(u_i(t) - \bar{u}(t)\big)^2}
$$

kde $u_i(t)$ je napätie na elektróde $i$ v čase $t$ a $\bar{u}(t)$ je priemer všetkých 19 elektród v tom istom čase.

![Obrázok 8](../figures/mikrostav_krok_po_kroku.png)

**Obrázok 8.** Od napätia na 19 elektródach k jednej mape a jej GFP (sub-037, filter 2–20 Hz)

**Príklad výpočtu GFP.** GFP je obyčajná smerodajná odchýlka. Nepočíta sa však cez ľudí, ale cez 19 elektród v jednom okamihu. Výpočet pre okamih 420 ms z Obrázka 8:

1. **Priemer napätí:** súčet 19 hodnôt je 37,08 µV, priemer je 37,08 / 19 = **1,95 µV**.
2. **Odchýlky od priemeru:** od každej elektródy sa odčíta 1,95 µV. Týchto 19 čísel je **mapa**, ich súčet je vždy 0.
3. **Štvorce odchýlok** sa sčítajú.
4. **Vydelí sa 19 a odmocní.**

**Tabuľka 18.** Výpočet GFP v okamihu 420 ms (sub-037, filter 2–20 Hz)

| Elektróda | Napätie *uᵢ* (µV) | *uᵢ* − *ū* (µV) | (*uᵢ* − *ū*)² |
|:--|--:|--:|--:|
| Fp1 | +1,99 | +0,04 | 0,00 |
| Fp2 | −2,42 | −4,37 | 19,07 |
| F7 | +0,07 | −1,88 | 3,53 |
| F3 | +6,05 | +4,10 | 16,80 |
| Fz | +6,22 | +4,27 | 18,26 |
| F4 | +0,79 | −1,16 | 1,34 |
| F8 | −3,37 | −5,33 | 28,36 |
| T3 | −1,13 | −3,08 | 9,49 |
| C3 | +16,17 | **+14,22** | **202,29** |
| Cz | +11,83 | +9,88 | 97,52 |
| C4 | +3,91 | +1,96 | 3,85 |
| T4 | +9,41 | +7,46 | 55,60 |
| T5 | −3,39 | −5,35 | 28,58 |
| P3 | +6,71 | +4,76 | 22,62 |
| Pz | +5,59 | +3,63 | 13,20 |
| P4 | −2,54 | −4,50 | 20,21 |
| T6 | −2,70 | −4,65 | 21,63 |
| O1 | −7,48 | −9,43 | 88,97 |
| O2 | −8,63 | −10,58 | 112,03 |
| **Súčet** | **37,08** | **0,00** | **763,37** |

*Pozn.: ū = 37,08 / 19 = 1,95 µV. GFP = √(763,37 / 19) = √40,18 = 6,34 µV. Pri GFP sa delí počtom elektród (19), nie 18 ako pri výberovej smerodajnej odchýlke. Na hľadanie vrcholov to nemá vplyv, lebo všetky hodnoty sa zmenšia v rovnakom pomere.*

> Najväčší príspevok k súčtu má elektróda C3 (202,29 z 763,37), lebo je najďalej od priemeru. Čím viac sa elektródy líšia od priemeru, tým je mapa výraznejšia a GFP vyššie. Ak by všetky elektródy mali približne rovnaké napätie, mapa by bola bledá a GFP blízke nule.

Pre jeden okamih teda vzniknú tri rôzne veci:

**Tabuľka 19.** Mapa, GFP a vrchol GFP v jednom okamihu

| Pojem | Počet čísel | Význam |
|:--|--:|:--|
| mapa | 19 | odchýlky od priemeru, tvar rozloženia napätia |
| GFP | 1 | smerodajná odchýlka mapy, jej „sila“ |
| vrchol GFP | áno / nie | GFP je vyššie ako v oboch susedných okamihoch |

*Pozn.: GFP sa počíta pre každý okamih, vrchol je len niektorý z nich.*

> GFP sa vypočíta pre každý okamih (každé 2 ms) a vznikne krivka (Obrázok 8, krok 4). V okamihu 420 ms je GFP 6,34 µV, kým v susedných okamihoch 418 ms a 422 ms je to 6,30 a 6,32 µV. Ide teda o **vrchol GFP**. Vo vrcholoch je mapa najvýraznejšia a jej tvar je najstabilnejší. Medzi vrcholmi je mapa slabá a práve sa mení. Preto sa do ďalšej analýzy berú len mapy z vrcholov. U sub-037 je to 14 352 máp z 388 550 okamihov (777 s záznamu), teda približne 18 vrcholov za sekundu.

**Filter 2–20 Hz.** Pred výpočtom GFP sa signál prefiltruje na pásmo 2–20 Hz. Rovnaké nastavenie použil Chang [1] na tom istom datasete, takže výsledky sa dajú priamo porovnať. Filter odstráni dve zložky, ktoré tvar mapy len rušia:

- **pod 2 Hz:** pomalý posun signálu (drift), ktorý mení napätie na celej hlave naraz;
- **nad 20 Hz:** rýchle zložky (beta, gama, svalový šum), ktoré na krivke GFP vytvárajú drobné zúbky. Každý zúbok by sa rátal ako vrchol, hoci mapa v ňom nemá stály tvar.

![Obrázok 9](../figures/filter_gfp.png)

**Obrázok 9.** Krivka GFP a jej vrcholy pred filtrom a po filtri 2–20 Hz (sub-037, 60–61 s)

> Po filtri je krivka GFP hladšia a vrcholov je menej: v celom zázname sub-037 klesol ich počet z 20 208 (26,0 za sekundu) na 14 352 (18,5 za sekundu). Číslo okolo 20 za sekundu nie je náhodné. V pokoji so zatvorenými očami prevláda rytmus alfa s frekvenciou približne 10 Hz. Každá vlna alfa má kladnú a zápornú polovicu a v každej z nich má GFP jeden vrchol. Desať vĺn za sekundu tak dáva približne 20 vrcholov.

**Porovnanie dvoch máp.** Mapy vo vrcholoch sa majú roztriediť podľa tvaru. Na to je potrebné vedieť, ako veľmi sú si dve mapy podobné. Podobnosť sa meria **Pearsonovou koreláciou cez 19 elektród**. Je to ten istý vzorec ako pri korelácii dvoch premenných, len párovanými hodnotami nie sú ľudia, ale elektródy. Keďže priemer každej mapy je 0, vzorec sa zjednoduší:

$$
r = \frac{\sum_{i=1}^{19} a_i\, b_i}{\sqrt{\sum a_i^2 \cdot \sum b_i^2}}
$$

kde $a_i$ a $b_i$ sú hodnoty dvoch máp na elektróde $i$.

![Obrázok 10](../figures/korelacia_map.png)

**Obrázok 10.** Korelácia referenčnej mapy (60,420 s) s tromi ďalšími mapami z vrcholov GFP (sub-037, filter 2–20 Hz)

**Príklad výpočtu.** Referenčná mapa z okamihu 60,420 s (Tabuľka 18) sa porovná s mapou z okamihu 60,242 s.

**Tabuľka 20.** Výpočet korelácie dvoch máp

| Elektróda | Mapa 60,420 s *aᵢ* | Mapa 60,242 s *bᵢ* | *aᵢ* · *bᵢ* |
|:--|--:|--:|--:|
| Fp1 | +0,04 | +3,69 | +0,15 |
| Fp2 | −4,37 | +1,05 | −4,60 |
| F7 | −1,88 | +0,92 | −1,73 |
| F3 | +4,10 | −6,25 | −25,62 |
| Fz | +4,27 | −4,51 | −19,29 |
| F4 | −1,16 | −1,38 | +1,60 |
| F8 | −5,33 | +0,74 | −3,95 |
| T3 | −3,08 | −0,49 | +1,50 |
| C3 | +14,22 | −1,62 | −23,02 |
| Cz | +9,88 | −11,80 | −116,50 |
| C4 | +1,96 | −2,50 | −4,92 |
| T4 | +7,46 | −2,49 | −18,53 |
| T5 | −5,35 | +4,51 | −24,09 |
| P3 | +4,76 | −3,17 | −15,07 |
| Pz | +3,63 | −2,04 | −7,43 |
| P4 | −4,50 | +3,35 | −15,05 |
| T6 | −4,65 | +6,42 | −29,88 |
| O1 | −9,43 | +8,09 | −76,30 |
| O2 | −10,58 | +7,48 | −79,18 |
| **Súčet** | **0,00** | **0,00** | **−461,91** |

*Pozn.: Σaᵢ² = 763,37 (rovnaký súčet ako v Tabuľke 18), Σbᵢ² = 440,34. r = −461,91 / √(763,37 · 440,34) = −461,91 / 579,78 = −0,80. Hodnoty sú v µV.*

> Korelácia vyšla r = −0,80. Väčšina súčinov je záporná: kde má prvá mapa kladné napätie (C3, Cz), má druhá záporné, a naopak (O1, O2). Na Obrázku 10 je vidieť, že obe mapy majú **rovnaký tvar, len s opačnými farbami**. Ide o kladnú a zápornú polovicu tej istej vlny, teda o ten istý stav mozgu. Preto sa pri mikrostavoch používa **absolútna hodnota korelácie |r|**. Mapa s r = −0,80 je referenčnej mape rovnako podobná ako mapa s r = +0,80. Naopak mapa z okamihu 60,286 s má |r| = 0,06 a jej tvar je úplne iný.

**Zhlukovanie máp (modifikovaný k-means).** Z vrcholov GFP vznikne u každého človeka tabuľka máp. Napríklad sub-037 má 14 352 máp, teda tabuľku so 14 352 riadkami a 19 stĺpcami (elektródy). Máp je veľa, no ich tvary sa opakujú. Cieľom je nájsť niekoľko typických tvarov a každú mapu priradiť k jednému z nich. Ide o **zhlukovú analýzu**: objektmi nie sú ľudia, ale mapy a premennými sú elektródy.

Počet zhlukov je **k = 4**. Štyri typické mapy sa v literatúre o mikrostavoch objavujú najčastejšie a označujú sa A, B, C, D. Chang [1] na tom istom datasete použil riešenie so 4 aj so 7 mapami. Hypotézy H3 a H4 vychádzajú z riešenia so 4 mapami.

Postup je rovnaký ako pri bežnom k-means. Líši sa v dvoch veciach, preto sa nazýva **modifikovaný**:

- podobnosť mapy a šablóny sa neurčuje vzdialenosťou, ale absolútnou hodnotou korelácie |r|;
- mapa a jej „negatív“ (opačné farby) patria do toho istého zhluku.

**Tabuľka 21.** Jedno kolo modifikovaného k-means

| Krok | Čo sa robí |
|:--|:--|
| 1. Priradenie | Každá mapa z vrcholov GFP sa porovná so 4 šablónami pomocou \|r\|. Mapa patrí k šablóne, s ktorou má najväčšie \|r\|. |
| 2. Prepočet | Každá šablóna sa nahradí priemerom máp, ktoré k nej patria. Mapy s opačnými farbami sa pred priemerovaním otočia. |
| 3. Opakovanie | Kroky 1 a 2 sa opakujú, kým sa šablóny prestanú meniť. |

*Pozn.: Na začiatku sa ako šablóny vyberú náhodne 4 skutočné mapy z vrcholov GFP. Celý postup sa spustí 20-krát s rôznymi štartmi a ponechá sa najlepšie riešenie.*

> Výsledkom sú 4 **šablóny**, teda typické mapy daného človeka. Každá je priemerom tisícok podobných máp, preto je hladšia a výraznejšia než ktorákoľvek jednotlivá mapa. Ako sa šablóny menia počas výpočtu, ukazuje príklad v nasledujúcej časti.

**Príklad: k-means u jedného človeka.** Obrázok 11 ukazuje modifikovaný k-means na 14 352 mapách z vrcholov GFP účastníka sub-037. Na začiatku sa ako šablóny vyberú náhodne 4 mapy. Mapa z okamihu 60,420 s (Tabuľka 18) má s nimi |r| = 0,35; 0,32; 0,09 a 0,41, preto sa priradí k šablóne 4 (krok 1). Rovnako sa priradia všetky ostatné mapy. K šablóne 4 ich patrí 6 235 a ich priemer, po otočení máp so zápornou koreláciou, je nová šablóna 4 (krok 2). Potom sa oba kroky opakujú (krok 3).

![Obrázok 11](../figures/kmeans_kroky.png)

**Obrázok 11.** Modifikovaný k-means krok za krokom (sub-037, 14 352 máp z vrcholov GFP)

**GEV (Global Explained Variance).** Ako dobre 4 šablóny vystihujú mapy, sa meria hodnotou GEV. Je to obdoba koeficientu determinácie R² z regresie: udáva, aký podiel rozptylu všetkých máp z vrcholov GFP šablóny vysvetľujú. Pre každú mapu sa určia dve čísla:

- **GFP²** je rozptyl mapy, teda „koľko je v mape“. GFP je smerodajná odchýlka, preto je jej druhá mocnina rozptyl. Pre mapu z Tabuľky 18 je to 763,37 / 19 = 40,18 µV².
- **r²** je podiel rozptylu mapy, ktorý vysvetlí jej šablóna. Ak má mapa so svojou šablónou |r| = 0,55, šablóna vysvetlí 0,55² = 30 % jej rozptylu.

Ich súčin GFP² · r² je **vysvetlený rozptyl** mapy. GEV je súčet vysvetlených rozptylov vydelený súčtom všetkých rozptylov:

$$
\text{GEV} = \frac{\sum_{t=1}^{T} \text{GFP}_t^2 \cdot r_t^2}{\sum_{t=1}^{T} \text{GFP}_t^2}
$$

kde $t$ označuje jeden vrchol GFP, teda jednu mapu, a $T$ je počet vrcholov (u sub-037 je $T$ = 14 352). $\text{GFP}_t$ je GFP mapy v tomto vrchole a $r_t$ je korelácia tejto mapy so šablónou, ku ktorej bola priradená. Samotné $r_t$ sa počíta cez 19 elektród (Tabuľka 20), GEV potom sčíta výsledky cez všetky mapy.

**Tabuľka 22.** Príklad výpočtu GEV na troch mapách (sub-037)

| Mapa | GFP (µV) | GFP² (µV²) | \|r\| | r² | GFP² · r² (µV²) |
|:--|--:|--:|--:|--:|--:|
| 60,070 s | 7,84 | 61,52 | 0,94 | 0,89 | 54,82 |
| 60,286 s | 4,99 | 24,87 | 0,80 | 0,64 | 15,79 |
| 60,420 s | 6,34 | 40,18 | 0,55 | 0,30 | 12,25 |
| **Súčet** | | **126,57** | | | **82,87** |

*Pozn.: |r| je korelácia mapy s najbližšou zo 4 konečných šablón sub-037. GEV pre tieto tri mapy = 82,87 / 126,57 = 65,5 %. Výpočet je z nezaokrúhlených hodnôt.*

> Mapa z okamihu 60,070 s je takmer zhodná so svojou šablónou (|r| = 0,94), takže šablóna vysvetlí 89 % jej rozptylu. Mapa z okamihu 60,420 s je šablóne podobná len čiastočne (|r| = 0,55) a vysvetlí sa z nej 30 %. Výraznejšie mapy majú vo výpočte väčšiu váhu, lebo ich GFP² je väčšie. Slabá mapa, ktorá sa nehodí k žiadnej šablóne, preto GEV zníži len málo. Rovnaký výpočet pre všetkých 14 352 máp sub-037 dáva GEV = 1 007 413 / 1 259 468 = 80,0 %. K-means sa v každom kole snaží GEV zvýšiť (Tabuľka 23).

**Tabuľka 23.** Počet máp priradených k šablónam a GEV počas výpočtu (sub-037)

| Kolo | Šablóna 1 | Šablóna 2 | Šablóna 3 | Šablóna 4 | GEV (%) |
|:--|--:|--:|--:|--:|--:|
| štart (náhodné mapy) | 5 778 | 841 | 1 498 | 6 235 | 71,5 |
| 1 | 5 240 | 1 321 | 2 223 | 5 568 | 79,2 |
| 2 | 5 191 | 1 427 | 2 588 | 5 146 | 79,9 |
| 5 | 5 081 | 1 467 | 2 839 | 4 965 | 80,0 |
| 88 (koniec) | 5 850 | 1 592 | 2 253 | 4 657 | 80,0 |

*Pozn.: Súčet v každom riadku je 14 352 máp. Výpočet sa zastaví, keď sa GEV medzi dvoma kolami zmení o menej ako 0,00001 %. Zo spustení s 20 rôznymi náhodnými štartmi vyšlo GEV vždy medzi 79,8 % a 80,0 % a ponechalo sa najlepšie.*

> Už po prvom kole sa z náhodných máp stanú čisté tvary a GEV stúpne zo 71,5 % na 79,2 %. Od 5. kola sa GEV nemení (80,0 %). Šablóny sa ešte jemne dolaďujú a niekoľko stoviek máp na hranici dvoch tvarov sa presunie, no tvary šablón ostávajú rovnaké. Štyri šablóny tak u sub-037 vysvetľujú 80 % rozptylu všetkých máp. Zvyšných 20 % pripadá na šum a na mapy, ktoré sú práve v prechode medzi tvarmi.

**Mapy všetkých účastníkov.** Rovnaký postup (modifikovaný k-means, k = 4, 20 náhodných štartov) sa zopakuje pre každého z 88 účastníkov. Každý človek tak má svoje 4 šablóny. Na jedného človeka pripadalo v priemere 17 077 ± 4 001 máp z vrcholov GFP (od 5 266 po 32 166) a jeho 4 šablóny vysvetlili v priemere 68,3 ± 8,2 % ich rozptylu (GEV od 51,0 % po 87,1 %).

**Spoločné mapy.** Aby „mikrostav B“ znamenal u všetkých ľudí ten istý tvar, je potrebné nájsť **spoločné mapy** pre celý súbor. Šablóny jednotlivých ľudí sa však nedajú priamo spriemerovať, lebo poradie aj farby máp z k-means sú náhodné. „Mapa 1“ jedného človeka môže zodpovedať „mape 4“ iného človeka (Obrázok 12). Preto sa postupuje takto:

1. Zvolia sa referenčné mapy (na začiatku 4 šablóny jedného človeka).
2. Šablóny každého človeka sa **zoradia**. Zo všetkých 24 možných poradí sa vyberie to, v ktorom sú štyri dvojice „šablóna a referenčná mapa“ najpodobnejšie (najväčší súčet r²).
3. Šablóny so zápornou koreláciou sa **otočia**.
4. Pre každú zo 4 pozícií sa vypočíta **priemer** cez všetkých 88 ľudí. Tieto priemery sa stanú novými referenčnými mapami.
5. Kroky 2 až 4 sa opakujú, kým sa referenčné mapy prestanú meniť.

![Obrázok 12](../figures/priemerovanie_map.png)

**Obrázok 12.** Zoradenie a otočenie šablón pred priemerovaním (ukážka na troch účastníkoch)

Výsledok mierne závisí od toho, ktorý človek dá referenčné mapy na začiatku. Preto sa postup spustil 88-krát, zakaždým so šablónami iného človeka. Ponechalo sa riešenie s najvyšším priemerným r² medzi šablónami ľudí a spoločnými mapami (r² = 0,73). K rovnakému riešeniu viedlo 64 z 88 štartov.

Rovnakým postupom sa vypočítali aj mapy pre každú skupinu zvlášť (CN, AD, FTD). Spoločné mapy sa pomenovali podľa tvaru tak, ako sa označujú v literatúre [9]: **A** (os vpravo vpredu ↔ vľavo vzadu), **B** (os vľavo vpredu ↔ vpravo vzadu), **C** (predok ↔ zadok hlavy) a **D** (predná časť ↔ stred hlavy).

![Obrázok 13](../figures/mapy_ABCD.png)

**Obrázok 13.** Spoločné mapy mikrostavov A–D pre všetkých účastníkov a pre jednotlivé skupiny

**Tabuľka 24.** Mapy mikrostavov v skupinách

| Skupina | n | Vrcholy GFP na človeka | GEV (%) | r (A) | r (B) | r (C) | r (D) |
|:--|--:|--:|--:|--:|--:|--:|--:|
| CN | 29 | 18 610 ± 2 210 | 72,3 ± 7,8 | 0,993 | 0,975 | 0,995 | 0,987 |
| AD | 36 | 16 482 ± 4 700 | 67,5 ± 6,9 | 0,993 | 0,996 | 0,997 | 0,988 |
| FTD | 23 | 16 074 ± 4 147 | 64,5 ± 8,6 | 0,982 | 0,988 | 0,997 | 0,990 |

*Pozn.: Hodnoty sú priemer ± SD. GEV = podiel rozptylu máp človeka, ktorý vysvetlia jeho vlastné 4 šablóny. r = korelácia mapy skupiny so spoločnou mapou. U sub-037 vyšlo GEV 80,9 %, mierne viac ako v Tabuľke 23 (80,0 %). Knižnica pycrostates, ktorou sa počítali všetci účastníci, totiž počíta novú šablónu presnejšou metódou (prvý hlavný komponent máp namiesto priemeru otočených máp).*

> Mapy všetkých troch skupín sú takmer zhodné so spoločnými mapami (r od 0,975 do 0,997). Pacienti s AD a FTD teda nemajú iné tvary mikrostavov ako zdraví ľudia. Rozdiely medzi skupinami preto treba hľadať v tom, **ako dlho a ako často** sa jednotlivé mapy objavujú, nie v ich tvare. To umožňuje použiť pre všetkých 88 ľudí tie isté spoločné mapy A–D. GEV je najvyššie v skupine CN (72,3 %) a najnižšie v skupine FTD (64,5 %). Mapy pacientov sa teda k štyrom šablónam hodia o niečo horšie. Či je tento rozdiel štatisticky významný, sa v tejto práci netestuje.

**Čo mapy predstavujú.** Mapa je len rozloženie napätia na povrchu hlavy a vytvára ju naraz veľa zdrojov v mozgu. Aké oblasti sú pri jednotlivých mapách aktívne, sa skúmalo súčasným meraním EEG a funkčnej magnetickej rezonancie (fMRI). Hľadalo sa, ktoré oblasti mozgu sú aktívnejšie práve vtedy, keď je na hlave daná mapa. Výsledky zhŕňa prehľad Michela a Koeniga [9] (Tabuľka 25).

**Tabuľka 25.** Mapy mikrostavov a siete mozgu, s ktorými sa spájajú

| Mapa | Tvar na hlave | Oblasti a sieť mozgu (fMRI) | Zjednodušený význam |
|:--|:--|:--|:--|
| A | os vpravo vpredu ↔ vľavo vzadu | spánkové oblasti, sluchová sieť | spracovanie zvukov a reči |
| B | os vľavo vpredu ↔ vpravo vzadu | tylové oblasti, zraková sieť | zrakové predstavy |
| C | predok ↔ zadok hlavy | predný cingulárny kôr a insula (sieť salience), podľa novších prác aj zadné stredné oblasti | vnímanie dôležitého a vlastného tela |
| D | predná časť ↔ stred hlavy | čelové a temenné oblasti, pozornostná sieť | sústredenie a riadenie pozornosti |

*Pozn.: Priradenie vychádza z korelácií EEG a fMRI, nie z priameho merania zdrojov. Pri mapách C a D sa štúdie v priradení oblastí čiastočne líšia [9].*

> Mikrostavy sa teda dajú chápať ako krátke obdobia, keď v mozgu prevláda činnosť jednej siete. Mikrostav B sa spája so zrakovou sieťou, ktorá je aktívna aj pri zatvorených očiach, napríklad pri zrakových predstavách. Dlhšie trvanie mikrostavu B pri demencii [1, 6] (hypotéza H3) by preto mohlo znamenať, že mozog pomalšie prepína medzi sieťami. Ide však len o možné vysvetlenie, ktoré táto práca neoveruje.

**Back-fitting.** Spoločné mapy A–D hovoria, aké tvary má mozgová aktivita, ale nie kedy a ako dlho sa objavujú. Preto sa mapy „priložia späť“ na celý záznam každého človeka (back-fitting), rovnako ako v práci Changa [1]:

1. Každá mapa vo vrchole GFP sa porovná so 4 spoločnými mapami a dostane značku tej, s ktorou má najväčšie |r|.
2. Každý okamih medzi vrcholmi dostane značku **najbližšieho vrcholu**. Hranica medzi dvoma mikrostavmi je teda v strede medzi vrcholmi s rôznou značkou.
3. Po sebe idúce okamihy s rovnakou značkou tvoria **úsek** mikrostavu.
4. Prvý a posledný úsek záznamu (a každého súvislého kúska medzi strihmi) sa vynechá, lebo nie je známe, kedy začal alebo skončil.

![Obrázok 14](../figures/backfitting_ABCD.png)

**Obrázok 14.** Back-fitting spoločných máp A–D na záznam sub-037 (úsek 60,0–60,4 s)

Z úsekov sa pre každý mikrostav vypočítajú tri parametre:

**Tabuľka 26.** Parametre mikrostavov

| Parameter | Výpočet | Jednotka | Význam |
|:--|:--|:--|:--|
| trvanie | celkový čas mikrostavu / počet jeho úsekov | ms | ako dlho mikrostav v priemere trvá |
| výskyt | počet úsekov / dĺžka záznamu | za sekundu | ako často sa mikrostav objaví |
| pokrytie | celkový čas mikrostavu / dĺžka záznamu · 100 | % | akú časť záznamu mikrostav zaberá |

*Pozn.: Dĺžka záznamu je čas všetkých započítaných úsekov (bez krajných). Pokrytia štyroch mikrostavov dávajú spolu 100 %.*

**Príklad: sub-037.** Po vynechaní dvoch krajných úsekov ostalo 776,64 s záznamu a 7 725 úsekov. Mikrostav B má 1 518 úsekov, ktoré spolu trvajú 111,64 s. Trvanie B je teda 111 636 ms / 1 518 = 73,5 ms, výskyt 1 518 / 776,64 s = 1,95 za sekundu a pokrytie 111,64 / 776,64 = 14,4 %.

**Tabuľka 27.** Parametre mikrostavov u sub-037

| Mikrostav | Počet úsekov | Celkový čas (s) | Trvanie (ms) | Výskyt (za s) | Pokrytie (%) |
|:--|--:|--:|--:|--:|--:|
| A | 1 411 | 97,52 | 69,1 | 1,82 | 12,6 |
| B | 1 518 | 111,64 | 73,5 | 1,95 | 14,4 |
| C | 2 666 | 391,11 | 146,7 | 3,43 | 50,4 |
| D | 2 130 | 176,37 | 82,8 | 2,74 | 22,7 |
| **Spolu** | **7 725** | **776,64** | | | **100,0** |

> U sub-037 prevláda mikrostav C: zaberá polovicu záznamu a jeho úseky sú najdlhšie (146,7 ms). Ostatné mikrostavy trvajú 70 až 80 ms. Mikrostav sa teda drží niekoľko desiatok až stoviek milisekúnd a potom sa prepne. To zodpovedá predstave stabilných úsekov z úvodu tejto časti. Rovnaký výpočet sa urobí pre všetkých 88 ľudí. Každý človek tak dostane 12 čísel (4 mikrostavy × 3 parametre), ktoré sa použijú v testoch hypotéz H3 a H4.

**Parametre všetkých účastníkov.** Back-fitting sa urobil pre všetkých 88 ľudí. Na jedného človeka pripadlo v priemere 792 ± 139 s započítaného záznamu a 11 433 ± 2 792 úsekov mikrostavov. Výsledná tabuľka `mikrostavy_parametre.csv` má 88 riadkov a 12 stĺpcov parametrov (4 mikrostavy × 3 parametre).

**Tabuľka 28.** Parametre mikrostavov všetkých účastníkov

| Mikrostav | Trvanie (ms) | Výskyt (za s) | Pokrytie (%) |
|:--|--:|--:|--:|
| A | 64,4 ± 11,2 | 3,5 ± 0,9 | 22,5 ± 6,6 |
| B | 67,4 ± 11,3 | 3,7 ± 0,8 | 24,6 ± 5,6 |
| C | 80,8 ± 25,3 | 3,9 ± 0,8 | 31,2 ± 11,0 |
| D | 64,7 ± 11,7 | 3,4 ± 0,9 | 21,8 ± 7,0 |

*Pozn.: Priemer ± SD cez 88 účastníkov. Pokrytia štyroch mikrostavov dávajú u každého človeka spolu 100 %.*

**Tabuľka 29.** Parametre mikrostavu B pre šesť účastníkov

| Účastník | Skupina | Trvanie (ms) | Výskyt (za s) | Pokrytie (%) |
|:--|:--|--:|--:|--:|
| sub-001 | AD | 60,2 | 2,41 | 14,5 |
| sub-002 | AD | 61,3 | 3,06 | 18,8 |
| sub-037 | CN | 73,5 | 1,95 | 14,4 |
| sub-038 | CN | 56,1 | 4,22 | 23,7 |
| sub-066 | FTD | 72,9 | 2,63 | 19,1 |
| sub-067 | FTD | 48,3 | 5,29 | 25,5 |

*Pozn.: Trvanie mikrostavu B je hlavná premenná hypotéz H3 a H4.*

> Mikrostavy trvajú v priemere 64 až 81 ms a každý sa objaví 3- až 4-krát za sekundu. Najviac času zaberá mikrostav C (31,2 %), ktorý má aj najdlhšie a najvariabilnejšie trvanie. Sub-037 je v tomto smere výnimočný (pokrytie C 50,4 %, Tabuľka 27). Medzi ľuďmi sú veľké rozdiely, napríklad trvanie mikrostavu B je v Tabuľke 29 od 48,3 do 73,5 ms. Či súvisia s diagnózou, sa overí v kapitole 2.6.

> **Záver.** Z EEG každého z 88 účastníkov sa určili štyri mikrostavy A–D so spoločnými mapami pre všetkých ľudí. Pre každý mikrostav sa vypočítalo trvanie, výskyt a pokrytie, spolu 12 parametrov na človeka. Spolu s 25 príznakmi relatívneho výkonu v oblastiach tvoria vstup pre popisnú štatistiku, testy hypotéz a viacrozmerné metódy v ďalších kapitolách.

### Popisná štatistika a kontrola dát

**Cieľ.** Opísať hlavné premenné hypotéz v jednotlivých skupinách a overiť, či ich rozdelenie umožňuje použiť zvolené testy.

**Postup výpočtu.** Všetky výpočty v tejto kapitole majú rovnaké dva kroky:

1. **Jedno číslo na človeka.** Z tabuliek príznakov sa pre každého človeka vypočíta jedna hodnota každej premennej. Pri výkone je to **relatívny výkon celej hlavy**, teda priemer relatívneho výkonu pásma cez všetkých 19 elektród. Pomer theta/alfa je podiel dvoch takých priemerov. Trvanie mikrostavu B je už jedno číslo na človeka (Tabuľka 29). Celá hlava sa zvolila preto, lebo spomalenie EEG pri AD nie je obmedzené na jednu oblasť [4]. Každá hypotéza sa tak overí jedným testom.
2. **Štatistiky cez ľudí, v každej skupine zvlášť.** Hodnoty ľudí z jednej skupiny (CN 29, AD 36, FTD 23) tvoria jeden stĺpec čísel. Z neho sa vypočíta priemer, smerodajná odchýlka, medián a šikmosť. Smerodajná odchýlka sa počíta s *n* − 1 v menovateli:

$$
SD = \sqrt{\frac{\sum_{i=1}^{n} (x_i - \bar x)^2}{n-1}}
$$

kde $x_i$ je hodnota *i*-teho človeka v skupine a $\bar x$ je priemer skupiny. V každej skupine zvlášť sa overuje aj normalita a hľadajú sa odľahlé hodnoty.

```text
KROK 1 – každý človek zvlášť                       (príklad sub-037, CN)
  theta na Fp1, Fp2, …, O2  (19 hodnôt)  → priemer = 9,40 %
  alfa  na Fp1, Fp2, …, O2  (19 hodnôt)  → priemer = 10,02 %
  pomer theta/alfa = 9,40 / 10,02 = 0,94
  trvanie mikrostavu B                    = 73,5 ms
        ⋮  rovnako pre všetkých 88 ľudí
  → tabuľka: 88 riadkov (ľudia) × stĺpce (premenné)

KROK 2 – každá skupina zvlášť
  CN:  29 hodnôt pomeru → priemer, SD, medián, šikmosť, normalita
  AD:  36 hodnôt pomeru → priemer, SD, medián, šikmosť, normalita
  FTD: 23 hodnôt pomeru → priemer, SD, medián, šikmosť, normalita
```

Pomer theta/alfa hovorí, koľko pomalých vĺn theta pripadá na vlny alfa. Čím je vyšší, tým je EEG „pomalšie“. U sub-037 (CN) je 0,94. U sub-001 (AD) je theta 10,28 % a alfa len 2,49 %, pomer je teda 10,28 / 2,49 = 4,13.

**Tabuľka 30.** Hlavné premenné hypotéz H1, H3 a H4 podľa skupiny

| Premenná | Skupina | *n* | Priemer | SD | Medián | Min–max | Šikmosť |
|:--|:--|--:|--:|--:|--:|:--:|--:|
| pomer theta/alfa | CN | 29 | 1,61 | 0,80 | 1,40 | 0,48–3,43 | 0,85 |
| | AD | 36 | 2,97 | 1,13 | 3,29 | 0,78–5,97 | −0,05 |
| | FTD | 23 | 2,60 | 0,91 | 2,46 | 0,77–4,19 | −0,05 |
| trvanie B (ms) | CN | 29 | 62,1 | 6,3 | 61,9 | 47,0–75,9 | −0,15 |
| | AD | 36 | 71,5 | 12,7 | 69,2 | 51,6–105,0 | 0,78 |
| | FTD | 23 | 67,5 | 11,4 | 70,2 | 48,3–92,5 | 0,07 |

*Pozn.: Pomer theta/alfa je vypočítaný z relatívneho výkonu celej hlavy (priemer 19 elektród). SD – smerodajná odchýlka.*

![Obrázok 15](../figures/hlavne_premenne.png)

**Obrázok 15.** Pomer theta/alfa a trvanie mikrostavu B v jednotlivých skupinách. Body sú jednotliví ľudia, obdĺžnik ohraničuje medzikvartilové rozpätie a čiara v ňom je medián.

> Pomer theta/alfa je v skupine AD v priemere takmer dvakrát vyšší ako v skupine CN (2,97 oproti 1,61). Skupina FTD je medzi nimi (2,60). Trvanie mikrostavu B je najkratšie v skupine CN (62,1 ms) a najdlhšie v skupine AD (71,5 ms). Obe premenné sa teda menia v smere, ktorý predpokladajú hypotézy H1 a H3. Rozptyl je však v skupinách pacientov väčší: smerodajná odchýlka trvania B je v skupine AD dvakrát väčšia ako v skupine CN (12,7 oproti 6,3 ms) a skupiny sa výrazne prekrývajú (Obrázok 15). Či sú rozdiely štatisticky významné, sa overí v kapitole 2.6. Predtým je potrebné overiť normalitu a zhodu rozptylov.

**Overenie predpokladov.** ANOVA predpokladá, že premenná má v každej skupine normálne rozdelenie a že rozptyly skupín sú rovnaké. Normalita sa overí Shapirovým–Wilkovým testom zvlášť v každej skupine a zhoda rozptylov Levenovým testom (Brown–Forsythe):

- H₀: premenná má v skupine normálne rozdelenie (resp. rozptyly skupín sú rovnaké),
- H₁: rozdelenie nie je normálne (resp. aspoň jeden rozptyl sa líši).

Normalitu je dobré posúdiť aj graficky, Q-Q grafom. Hodnoty skupiny sa zoradia od najmenšej po najväčšiu a každá sa zakreslí oproti hodnote, ktorú by na rovnakom mieste poradia mala pri normálnom rozdelení. Ak je rozdelenie normálne, body ležia na priamke (Obrázok 16).

![Obrázok 16](../figures/qq_hlavne.png)

**Obrázok 16.** Q-Q grafy pomeru theta/alfa a trvania mikrostavu B v jednotlivých skupinách. Červeným rámikom sú označené skupiny, v ktorých Shapirov–Wilkov test zamieta normalitu.

**Tabuľka 31.** Overenie predpokladov ANOVA pre hlavné premenné

| Premenná | Test | Skupina | Štatistika | *p* |
|:--|:--|:--|--:|--:|
| pomer theta/alfa | Shapiro–Wilk | CN | *W* = 0,913 | **0,021** |
| | | AD | *W* = 0,942 | 0,058 |
| | | FTD | *W* = 0,969 | 0,658 |
| | Levene (Brown–Forsythe) | všetky | *F*(2, 85) = 1,87 | 0,160 |
| trvanie B | Shapiro–Wilk | CN | *W* = 0,987 | 0,966 |
| | | AD | *W* = 0,935 | **0,037** |
| | | FTD | *W* = 0,969 | 0,666 |
| | Levene (Brown–Forsythe) | všetky | *F*(2, 85) = 6,48 | **0,002** |

*Pozn.: Tučne sú hodnoty *p* < 0,05, teda prípady, keď sa predpoklad zamieta.*

> Pri pomere theta/alfa sa normalita zamieta v skupine CN (*p* = 0,021). Na Q-Q grafe je vidieť, že niekoľko zdravých ľudí má pomer výrazne vyšší, než by zodpovedalo normálnemu rozdeleniu (body vpravo hore nad priamkou). Rozptyly skupín sú zhodné (*p* = 0,160). Pri trvaní mikrostavu B sa normalita zamieta v skupine AD (*p* = 0,037) a zamieta sa aj zhoda rozptylov (*p* = 0,002). V skupine AD je teda trvanie B oveľa rozptýlenejšie ako v skupine CN (SD 12,7 oproti 6,3 ms, Tabuľka 30).

> **Záver.** Pri oboch hlavných premenných je aspoň jeden predpoklad ANOVA porušený. Podľa pravidla na výber testu sa preto hypotézy H1 a H3 overia **Kruskalovým–Wallisovým testom**, ktorý normalitu ani zhodu rozptylov nevyžaduje. Pri hypotéze H4 sa použije Spearmanova korelácia, ktorá normalitu tiež nepredpokladá.

**Odľahlé hodnoty.** Odľahlá hodnota je človek, ktorého hodnota leží ďaleko od ostatných v jeho skupine. Hľadá sa pravidlom **1,5·IQR**, ktoré sa používa aj pri krabicovom grafe:

1. Vypočíta sa dolný kvartil Q1 (25 % ľudí má menšiu hodnotu) a horný kvartil Q3 (75 % ľudí má menšiu hodnotu).
2. Ich rozdiel je medzikvartilové rozpätie IQR = Q3 − Q1. V tomto rozpätí leží stredná polovica skupiny.
3. Hranice sú Q1 − 1,5·IQR a Q3 + 1,5·IQR. Hodnota mimo nich je odľahlá.

Napríklad pri trvaní mikrostavu B v skupine CN je Q1 = 58,6 ms a Q3 = 65,4 ms, teda IQR = 6,8 ms a 1,5·IQR = 10,2 ms. Hranice sú 58,6 − 10,2 = 48,4 ms a 65,4 + 10,2 = 75,6 ms. Mimo nich ležia dvaja ľudia: sub-060 (47,0 ms) a sub-054 (75,9 ms) (Obrázok 17).

![Obrázok 17](../figures/odlahle_iqr.png)

**Obrázok 17.** Pravidlo 1,5·IQR v skupine CN. Modrý pás je medzikvartilové rozpätie (Q1 až Q3), červené prerušované čiary sú hranice. Odľahlé hodnoty sú zvýraznené červenou.

**Tabuľka 32.** Hranice pre odľahlé hodnoty podľa pravidla 1,5·IQR

| Premenná | Skupina | Q1 | Q3 | IQR | Dolná hranica | Horná hranica | Odľahlé hodnoty |
|:--|:--|--:|--:|--:|--:|--:|:--|
| pomer theta/alfa | CN | 1,08 | 1,97 | 0,89 | −0,25 | 3,30 | sub-060 (3,43) |
| | AD | 2,23 | 3,76 | 1,52 | −0,05 | 6,04 | – |
| | FTD | 1,94 | 3,36 | 1,42 | −0,18 | 5,48 | – |
| trvanie B (ms) | CN | 58,6 | 65,4 | 6,8 | 48,4 | 75,6 | sub-060 (47,0), sub-054 (75,9) |
| | AD | 62,0 | 79,8 | 17,9 | 35,1 | 106,7 | – |
| | FTD | 58,5 | 75,4 | 16,8 | 33,3 | 100,6 | – |

*Pozn.: Hranice sa počítajú v každej skupine zvlášť, lebo skupiny sa líšia polohou aj rozptylom.*

> Odľahlé hodnoty sú len v skupine CN. Táto skupina má malý rozptyl, a preto sú jej hranice úzke. V skupine AD má síce sub-030 trvanie B až 105,0 ms, no rozptyl skupiny je taký veľký, že ani táto hodnota hranicu 106,7 ms neprekročí. Účastník sub-060 je odľahlý v oboch premenných: na zdravého človeka má vysoký pomer theta/alfa a krátke trvanie mikrostavu B. Jeho záznam je však v poriadku: má 342 ponechaných epoch a prah 287,5 µV, čo je blízko mediánu skupiny CN (384 epoch, 278 µV). Ide teda o skutočnú hodnotu, nie o chybu merania. Hodnota sub-054 je len tesne nad hranicou (75,9 oproti 75,6 ms).

> **Záver.** Odľahlé hodnoty nie sú chybami merania, preto sa z analýzy nevyraďujú. Kruskalov–Wallisov test navyše pracuje s poradím, nie s hodnotami. Extrémna hodnota tak dostane len najvyššie alebo najnižšie poradie a výsledok testu ovplyvní len málo.

**Spektrálny profil (premenné H2).** Hypotéza H2 porovnáva skupiny AD a CN naraz v štyroch premenných: v relatívnom výkone pásiem delta, theta, alfa a beta na celej hlave. Pásmo gama sa vynecháva. Relatívne výkony všetkých piatich pásiem dávajú spolu 100 %, takže gama je vždy dopočítateľná zo zvyšných štyroch a nenesie novú informáciu. Pre úplnosť je v Tabuľke 33 uvedená aj skupina FTD.

**Tabuľka 33.** Relatívny výkon v pásmach na celej hlave (%) podľa skupiny

| Pásmo | Skupina | *n* | Priemer | SD | Medián | Šikmosť |
|:--|:--|--:|--:|--:|--:|--:|
| delta | CN | 29 | 78,51 | 4,33 | 79,06 | −1,10 |
| | AD | 36 | 80,42 | 3,42 | 81,23 | −0,74 |
| | FTD | 23 | 79,34 | 5,08 | 80,90 | −1,12 |
| theta | CN | 29 | 9,14 | 0,69 | 9,04 | 1,39 |
| | AD | 36 | 10,45 | 1,57 | 10,13 | 0,90 |
| | FTD | 23 | 9,87 | 2,56 | 9,27 | 2,91 |
| alfa | CN | 29 | 7,18 | 3,81 | 6,44 | 1,36 |
| | AD | 36 | 4,22 | 2,22 | 3,28 | 1,56 |
| | FTD | 23 | 4,37 | 2,17 | 3,94 | 1,80 |
| beta | CN | 29 | 3,62 | 0,86 | 3,54 | 1,75 |
| | AD | 36 | 3,17 | 1,08 | 2,83 | 3,01 |
| | FTD | 23 | 3,77 | 1,68 | 3,35 | 1,99 |

*Pozn.: Relatívny výkon pásma je priemer cez 19 elektród. Zvyšok do 100 % tvorí pásmo gama (CN 1,54 %, AD 1,74 %, FTD 2,65 %).*

![Obrázok 18](../figures/pasma_cela_hlava.png)

**Obrázok 18.** Relatívny výkon v pásmach delta, theta, alfa a beta na celej hlave. Body sú jednotliví ľudia, obdĺžnik ohraničuje medzikvartilové rozpätie a čiara v ňom je medián.

> V porovnaní so skupinou CN má skupina AD vyšší podiel pomalých pásiem (delta 80,4 oproti 78,5 %, theta 10,5 oproti 9,1 %) a nižší podiel rýchlych pásiem (alfa 4,2 oproti 7,2 %, beta 3,2 oproti 3,6 %). Celý profil sa teda posúva k nižším frekvenciám, ako predpokladá hypotéza H2. Najväčší rozdiel je v pásme alfa: priemer skupiny AD je o 41 % nižší ako priemer skupiny CN.
>
> Rozdelenia však nie sú symetrické. Pásma theta, alfa a beta majú kladnú šikmosť (až 3,01), teda dlhý pravý chvost. Väčšina ľudí má nízke hodnoty a niekoľko ľudí výrazne vysoké, napríklad dvaja zdraví ľudia majú alfu nad 17 % (Obrázok 18). Pásmo delta má naopak zápornú šikmosť.

> **Záver.** Skupina AD má profil výkonu posunutý k pomalším pásmam. Silná šikmosť pásiem theta, alfa a beta však naznačuje, že rozdelenie nie je normálne. Hotellingov T² normalitu predpokladá, preto sa v ďalšom kroku overí, či rozdelenie zlepší logaritmická transformácia.

**Transformácia.** Relatívny výkon je podiel, ktorý môže byť len medzi 0 a 1. Pri malých pásmach (theta, alfa, beta) sú hodnoty natlačené pri nule a rozdelenie má dlhý pravý chvost. Pri pásme delta sú hodnoty natlačené pri hornej hranici a chvost je vľavo. Obyčajný logaritmus $\log_{10} p$ pomôže malým pásmam, no rozdelenie delty ešte viac zošikmí. Preto sa použije **logit**, teda logaritmus pomeru pásma k zvyšku výkonu:

$$
\text{logit}(p) = \log_{10}\frac{p}{1-p}
$$

Pri malom podiele je $1 - p$ takmer 1 a logit sa takmer nelíši od obyčajného logaritmu. Pri veľkom podiele, ako je delta, roztiahne hodnoty natlačené pri hornej hranici.

Napríklad u sub-001 (AD) je relatívny výkon alfa $p = 0{,}0249$. Pomer k zvyšku je $0{,}0249 / 0{,}9751 = 0{,}0255$ a logit je $\log_{10} 0{,}0255 = -1{,}59$. Obyčajný logaritmus by dal $-1{,}60$, teda takmer to isté. U toho istého človeka je delta $p = 0{,}8346$. Pomer k zvyšku je $0{,}8346 / 0{,}1654 = 5{,}05$ a logit je $0{,}70$, kým obyčajný logaritmus by dal $-0{,}08$.

![Obrázok 19](../figures/logit_pred_po.png)

**Obrázok 19.** Rozdelenie relatívneho výkonu alfa a delta v skupinách CN a AD pred transformáciou (vľavo) a po nej (vpravo). V rámčeku je šikmosť a *p*-hodnota Shapirovho–Wilkovho testu; zelený rámček znamená, že normalita sa nezamieta ani v jednej skupine.

**Tabuľka 34.** Šikmosť a Shapirov–Wilkov test pred transformáciou a po nej

| Pásmo | Skupina | Šikmosť pôvodné | *p* pôvodné | *p* log | Šikmosť logit | *p* logit |
|:--|:--|--:|--:|--:|--:|--:|
| delta | CN | −1,10 | **0,012** | **0,005** | −0,76 | 0,092 |
| | AD | −0,74 | 0,051 | **0,027** | −0,47 | 0,216 |
| theta | CN | 1,39 | **0,006** | **0,025** | 1,19 | **0,021** |
| | AD | 0,90 | **0,019** | 0,156 | 0,63 | 0,127 |
| alfa | CN | 1,36 | **0,003** | 0,729 | 0,20 | 0,690 |
| | AD | 1,56 | **< 0,001** | **0,001** | 0,99 | **0,001** |
| beta | CN | 1,75 | **< 0,001** | **0,034** | 1,02 | **0,029** |
| | AD | 3,01 | **< 0,001** | **0,001** | 1,66 | **0,001** |

*Pozn.: Tučne sú hodnoty *p* < 0,05, teda prípady, keď sa normalita zamieta. „log“ = $\log_{10} p$, „logit“ = $\log_{10}(p / (1 - p))$.*

> Bez transformácie je normalita zamietnutá v 7 z 8 prípadov, po obyčajnom logaritme v 6 a po logite v 4. Logit zmenšil šikmosť všetkých pásiem: pri alfe v skupine CN z 1,36 na 0,20 a pri bete v skupine AD z 3,01 na 1,66. Pri delte je normalita po logite v poriadku v oboch skupinách, kým obyčajný logaritmus ju ešte zhoršil. Úplne normálne rozdelenie sa však nedosiahlo: v pásmach alfa a beta skupiny AD zostáva niekoľko ľudí s vysokými hodnotami (Obrázok 19 vpravo hore).

> **Záver.** Pre test H2 sa použijú hodnoty po transformácii logit, ktoré sú normálnemu rozdeleniu bližšie. Hotellingov T² je pri skupinách s viac ako 20 ľuďmi voči miernemu porušeniu normality pomerne odolný. Výsledok sa preto v kapitole 2.6 doplní Mann–Whitneyho testom pre každé pásmo zvlášť, ktorý normalitu nepredpokladá.

**Zhoda kovariančných matíc.** Hotellingov T² okrem normality predpokladá, že obe skupiny majú rovnakú **kovariančnú maticu**. Je to tabuľka 4 × 4: na diagonále sú rozptyly štyroch pásiem a mimo nej kovariancie, ktoré hovoria, ako sa dve pásma menia spolu. Napríklad keď u človeka stúpne podiel delty, klesne podiel alfy (v skupine CN je ich korelácia −0,95). Je to viacrozmerná obdoba predpokladu zhody rozptylov pri ANOVA. Overuje sa **Boxovým M testom**:

- H₀: kovariančné matice skupín AD a CN sú rovnaké,
- H₁: kovariančné matice sa líšia.

**Viacrozmerné odľahlé hodnoty.** Pravidlo 1,5·IQR posudzuje každé pásmo samostatne. Človek však môže mať každé pásmo v norme, a pritom nezvyčajnú ich kombináciu. Takého človeka odhalí **Mahalanobisova vzdialenosť** $D^2$, teda vzdialenosť človeka od priemeru jeho skupiny, ktorá zohľadňuje rozptyly aj korelácie pásiem. Nízka alfa spolu s vysokou deltou je bežná kombinácia, a preto dá malú vzdialenosť. Nízka alfa spolu s vysokou betou je nezvyčajná a dá veľkú vzdialenosť. Ak sú dáta normálne, $D^2$ má rozdelenie χ² so 4 stupňmi voľnosti (4 pásma). Človek je odľahlý, ak $D^2$ prekročí hranicu χ²(4) pre α = 0,001, čo je 18,47.

![Obrázok 20](../figures/kovariancia_mahalanobis.png)

**Obrázok 20.** Vľavo smerodajné odchýlky pásiem po transformácii logit v skupinách CN a AD. Každý človek má pre pásmo jednu hodnotu (relatívny výkon celej hlavy po logite) a smerodajná odchýlka sa počíta cez ľudí v skupine (CN 29, AD 36). Vpravo Mahalanobisova vzdialenosť každého človeka od priemeru jeho skupiny v porovnaní s kvantilmi χ²(4); červená čiara je hranica pre odľahlé hodnoty.

**Tabuľka 35.** Predpoklady Hotellingovho T² pre skupiny AD a CN (hodnoty po transformácii logit)

| Kontrola | Výsledok | *p* | Záver |
|:--|:--|--:|:--|
| Boxov M test | *M* = 42,98; χ²(10) = 40,00 | **< 0,001** | kovariančné matice sa líšia |
| Mahalanobisova vzdialenosť, CN | najväčšia *D*² = 13,37 (sub-046) | – | bez odľahlých hodnôt |
| Mahalanobisova vzdialenosť, AD | najväčšia *D*² = 20,72 (sub-026) | – | 1 odľahlá hodnota |

*Pozn.: Hranica pre odľahlú hodnotu je χ²(4) pre α = 0,001, teda 18,47.*

> Kovariančné matice skupín sa líšia (*p* < 0,001). Najväčší rozdiel je v pásme theta: v skupine AD je smerodajná odchýlka dvakrát väčšia ako v skupine CN (0,070 oproti 0,035). V pásme alfa je to naopak, väčší rozptyl má skupina CN (Obrázok 20 vľavo). Líšia sa aj korelácie, napríklad delta a alfa majú v skupine CN koreláciu −0,95 a v skupine AD −0,75. Boxov M test je citlivý aj na odchýlky od normality, ktorá tu nie je úplne splnená, rozdiel je však zreteľný aj priamo v smerodajných odchýlkach.
>
> Odľahlá je jedna osoba, sub-026 (AD), s *D*² = 20,72. Má nízku alfu (2,71 %), čo je v skupine AD bežné, ale zároveň pomerne vysokú betu (4,40 %) a najvyšší podiel gamy v celej skupine (6,92 %). Táto kombinácia je nezvyčajná. Vysoká gama môže pochádzať zo svalovej aktivity (Tabuľka 13) a sub-026 mal aj jeden z najvyšších prahov rozkmitu (415,4 µV, Tabuľka 9). Chybu merania to však nedokazuje, preto sa sub-026 z analýzy nevyraďuje.

> **Záver.** Predpoklad rovnakých kovariančných matíc nie je splnený. V kapitole 2.6 sa preto použije verzia Hotellingovho T² pre nerovnaké kovariančné matice, ktorá je viacrozmernou obdobou Welchovho t-testu. Výsledok sa overí aj bez sub-026, aby bolo jasné, či záver nezávisí od jedného človeka.

**Súhrn kapitoly.** Tabuľka 36 zhŕňa, čo kontrola dát ukázala a aký test sa podľa toho použije pri každej hypotéze.

**Tabuľka 36.** Výber testov podľa kontroly dát

| Hypotéza | Premenná | Normalita | Zhoda rozptylov | Odľahlé hodnoty | Test v kapitole 2.6 / 2.7 |
|:--|:--|:--|:--|:--|:--|
| H1 | pomer theta/alfa (celá hlava) | porušená (CN) | splnená | sub-060 (CN), ponechaný | Kruskal–Wallis, párovo Mann–Whitney s Bonferroniho korekciou |
| H2 | relatívny výkon delta, theta, alfa, beta (logit) | po transformácii čiastočne porušená | porušená (Boxov M) | sub-026 (AD), ponechaný | Hotellingov T² pre nerovnaké kovariančné matice, doplnený Mann–Whitneyho testom pre každé pásmo |
| H3 | trvanie mikrostavu B | porušená (AD) | porušená | sub-060, sub-054 (CN), ponechaní | Kruskal–Wallis, párovo Mann–Whitney s Bonferroniho korekciou |
| H4 | trvanie mikrostavu B a MMSE (AD + FTD) | porušená (AD) | – | – | Spearmanova korelácia |

*Pozn.: Žiadna hodnota nie je chybou merania, preto sa nevyraďuje nikto. Chýbajúce hodnoty sa v dátach nevyskytujú.*

> **Záver.** Hlavné premenné sa medzi skupinami líšia v smere, ktorý predpokladajú hypotézy: skupina AD má vyšší pomer theta/alfa, profil výkonu posunutý k pomalším pásmam a dlhšie trvanie mikrostavu B ako skupina CN. Ich rozdelenia však nie sú normálne a rozptyly skupín sa líšia, preto sa pri H1, H3 a H4 použijú neparametrické testy. Pri H2 sa použije verzia Hotellingovho testu, ktorá nevyžaduje rovnaké kovariančné matice.

### Testy rozdielov medzi skupinami

**Cieľ.** Overiť hypotézy H1–H3, teda či sa skupiny líšia v pomere theta/alfa, v spektrálnom profile a v trvaní mikrostavu B.

Testy sú zvolené podľa kontroly dát v predchádzajúcej kapitole (Tabuľka 36). Hladina významnosti je α = 0,05.

#### H1 · Pomer theta/alfa

- H₀: pomer theta/alfa má vo všetkých troch skupinách rovnaké rozdelenie,
- H₁: aspoň jedna skupina sa líši.

**Kruskalov–Wallisov test** nepracuje s hodnotami, ale s ich **poradím**. Všetkých 88 ľudí sa zoradí podľa pomeru theta/alfa od najmenšieho (poradie 1) po najväčší (poradie 88). Potom sa pre každú skupinu vypočíta priemerné poradie. Ak by sa skupiny nelíšili, priemerné poradie každej skupiny by bolo blízko stredu, teda (88 + 1) / 2 = 44,5. Čím viac sa priemerné poradia od seba líšia, tým je štatistika *H* väčšia:

$$
H = \frac{12}{n(n+1)} \sum_{j=1}^{3} \frac{R_j^2}{n_j} - 3(n+1)
$$

kde $n = 88$ je počet všetkých ľudí, $n_j$ je počet ľudí v skupine $j$ a $R_j$ je súčet poradí v skupine $j$. Pri platnosti H₀ má *H* približne rozdelenie χ² s 2 stupňami voľnosti (3 skupiny − 1).

![Obrázok 21](../figures/poradia_H1.png)

**Obrázok 21.** Poradie pomeru theta/alfa každého človeka medzi všetkými 88 ľuďmi. Zvislá čiara je priemerné poradie skupiny, bodkovaná čiara je stred poradí (44,5).

**Tabuľka 37.** Kruskalov–Wallisov test: pomer theta/alfa podľa skupiny

| Skupina | *n* | Medián | Súčet poradí $R_j$ | Priemerné poradie |
|:--|--:|--:|--:|--:|
| CN | 29 | 1,40 | 742 | 25,6 |
| AD | 36 | 3,29 | 2 040 | 56,7 |
| FTD | 23 | 2,46 | 1 134 | 49,3 |

*Pozn.: H(2) = 24,87; p < 0,001; ε² = 0,29. Kritická hodnota χ²(2) pre α = 0,05 je 5,99.*

Dosadenie do vzorca:

$$
H = \frac{12}{88 \cdot 89}\left(\frac{742^2}{29} + \frac{2040^2}{36} + \frac{1134^2}{23}\right) - 3 \cdot 89
= 0{,}001532 \cdot (18\,985 + 115\,600 + 55\,911) - 267 = 291{,}87 - 267 = 24{,}87
$$

> Hodnota *H* = 24,87 je oveľa väčšia ako kritická hodnota 5,99 (*p* < 0,001), preto sa H₀ zamieta. Pomer theta/alfa sa medzi skupinami líši. Veľkosť efektu ε² = 0,29 je veľká. Zdraví ľudia majú najnižšie poradia (priemer 25,6), pacienti s AD najvyššie (56,7). Skupina FTD je medzi nimi, bližšie k AD (49,3).

**Párové porovnania.** Kruskalov–Wallisov test hovorí len to, že sa niektoré skupiny líšia, nie ktoré. Preto sa skupiny porovnajú po dvojiciach Mann–Whitneyho testom a *p*-hodnoty sa vynásobia tromi (Bonferroniho korekcia). Veľkosť efektu sa vyjadrí ako $r = |z| / \sqrt{n_1 + n_2}$ (≈ 0,1 malý, 0,3 stredný, 0,5 veľký).

**Tabuľka 38.** Párové porovnania pomeru theta/alfa (Mann–Whitney, Bonferroniho korekcia)

| Dvojica | *U* | *z* | *p* | *p* (Bonferroni) | *r* |
|:--|--:|--:|--:|--:|--:|
| CN – AD | 175,0 | −4,58 | < 0,001 | **< 0,001** | 0,57 |
| CN – FTD | 132,0 | −3,71 | < 0,001 | **< 0,001** | 0,51 |
| AD – FTD | 505,0 | 1,41 | 0,160 | 0,479 | 0,18 |

*Pozn.: Presné hodnoty p (Bonferroni): CN – AD 0,00001; CN – FTD 0,0006.*

> Obe skupiny pacientov majú pomer theta/alfa významne vyšší ako zdraví ľudia (*p* < 0,001 po korekcii) a efekt je v oboch prípadoch veľký (*r* = 0,57 a 0,51). Medzi AD a FTD rozdiel významný nie je (*p* = 0,479). Medián skupiny AD (3,29) je síce vyšší ako medián skupiny FTD (2,46), no skupiny sa výrazne prekrývajú (Obrázok 21).

> **Záver H1.** H₀ sa zamieta. Pomer theta/alfa je pri AD aj FTD vyšší ako u zdravých ľudí, EEG pacientov je teda „pomalšie“. Hypotéza H1 predpokladala najvyšší pomer v skupine AD a ten skutočne najvyšší je. Rozdiel oproti FTD však nie je štatisticky významný. Pomer theta/alfa teda dobre odlišuje pacientov od zdravých, ale neodlišuje AD od FTD, rovnako ako mikrostavy v práci Changa [1].

#### H2 · Spektrálny profil AD a CN

- H₀: vektor priemerov relatívneho výkonu (delta, theta, alfa, beta) je v skupinách AD a CN rovnaký,
- H₁: vektory priemerov sa líšia aspoň v jednom pásme.

**Odkiaľ sú čísla.** Každý človek má štyri hodnoty (Tabuľka 34). Z nich sa v každej skupine vypočíta priemer a smerodajná odchýlka. Smerodajné odchýlky sú tie isté ako v Obrázku 20.

**Krok 1 – každé pásmo zvlášť.** Najprv sa pre každé pásmo vypočíta obyčajný Welchov t-test, teda rozdiel priemerov vydelený jeho štandardnou chybou:

$$
t = \frac{\text{priemer}_{AD} - \text{priemer}_{CN}}{\sqrt{\dfrac{SD_{AD}^2}{36} + \dfrac{SD_{CN}^2}{29}}}
$$

Napríklad pre alfu:

$$
\text{rozdiel} = -1{,}401 - (-1{,}164) = -0{,}237
$$

$$
\text{štandardná chyba} = \sqrt{\frac{0{,}200^2}{36} + \frac{0{,}236^2}{29}} = \sqrt{0{,}00112 + 0{,}00192} = \sqrt{0{,}00304} = 0{,}0551
$$

$$
t = \frac{-0{,}237}{0{,}0551} = -4{,}30, \qquad t^2 = 18{,}47
$$

**Tabuľka 39.** Priemery a smerodajné odchýlky pásiem po logite a Welchov *t* pre každé pásmo

| Pásmo | Priemer AD | Priemer CN | Rozdiel | SD AD | SD CN | Štandardná chyba | *t* | *t*² |
|:--|--:|--:|--:|--:|--:|--:|--:|--:|
| delta | 0,619 | 0,570 | 0,050 | 0,092 | 0,107 | 0,0251 | 1,97 | 3,90 |
| theta | −0,938 | −0,998 | 0,061 | 0,070 | 0,035 | 0,0134 | 4,55 | 20,74 |
| alfa | −1,401 | −1,164 | −0,237 | 0,200 | 0,236 | 0,0551 | −4,30 | 18,47 |
| beta | −1,502 | −1,436 | −0,066 | 0,121 | 0,096 | 0,0268 | −2,47 | 6,11 |

*Pozn.: Hodnoty sú po transformácii logit = log₁₀(p / (1 − p)). Rozdiel je počítaný z nezaokrúhlených priemerov. n AD = 36, n CN = 29.*

![Obrázok 22](../figures/profil_H2.png)

**Obrázok 22.** Priemery z Tabuľky 39 prevedené späť na percentá, s 95 % intervalom spoľahlivosti. Napríklad priemer alfy v skupine AD −1,401 zodpovedá 3,82 % a v skupine CN −1,164 zodpovedá 6,41 %.

**Krok 2 – všetky štyri pásma naraz (Hotellingov T²).** Hotellingov T² spojí štyri pásma do jedného testu. Nie je to však obyčajný súčet *t*² z Tabuľky 39 (3,90 + 20,74 + 18,47 + 6,11 = 49,22), lebo pásma sú navzájom korelované. Keď u človeka klesne alfa, stúpne delta, takže čiastočne merajú to isté. Hotellingov test túto spoločnú časť započíta len raz. Namiesto štyroch rozptylov $SD^2$ preto použije **kovariančné matice** skupín (4 × 4), ktoré obsahujú rozptyly aj korelácie pásiem:

$$
T^2 = \mathbf{d}^\top \left(\frac{\mathbf{S}_{AD}}{36} + \frac{\mathbf{S}_{CN}}{29}\right)^{-1} \mathbf{d}
$$

kde $\mathbf{d}$ je stĺpec „Rozdiel“ z Tabuľky 39 (štyri čísla) a $\mathbf{S}_{AD}$, $\mathbf{S}_{CN}$ sú kovariančné matice skupín. Zlomok v zátvorke je viacrozmerná obdoba výrazu $SD_{AD}^2/36 + SD_{CN}^2/29$ z kroku 1. Každá skupina má vlastnú maticu, preto test nevyžaduje rovnaké kovariančné matice, ktoré tu nie sú splnené (Tabuľka 35). Výsledok sa prevedie na *F*-štatistiku a stupne voľnosti sa určia postupom Krishnamoorthyho a Yu [10].

**Tabuľka 40.** Hotellingov T² pre nerovnaké kovariančné matice: AD vs. CN

| Súbor | *n* AD | *n* CN | *T*² | *F* | df | *p* |
|:--|--:|--:|--:|--:|:--|--:|
| všetci | 36 | 29 | 46,36 | 11,01 | 4; 57,1 | **< 0,001** |
| bez sub-026 | 35 | 29 | 43,60 | 10,35 | 4; 56,2 | **< 0,001** |

*Pozn.: Druhý riadok je kontrola bez viacrozmernej odľahlej hodnoty sub-026 (Tabuľka 35).*

> *T*² = 46,36 je o niečo menšie ako súčet 49,22. To je práve vplyv korelácie pásiem, ktorú test započítal len raz. *F*(4; 57,1) = 11,01 a *p* < 0,001, preto sa H₀ zamieta. Bez sub-026 je výsledok takmer rovnaký, záver teda nezávisí od jedného človeka.

**Krok 3 – ktoré pásma sa líšia.** Hotellingov test hovorí, že sa profily líšia, ale nie v ktorých pásmach. Preto sa každé pásmo porovná zvlášť Mann–Whitneyho testom. Ten normalitu nepredpokladá, takže výsledok nezávisí od transformácie. Pásma sú štyri, preto sa *p*-hodnoty násobia štyrmi (Bonferroniho korekcia).

**Tabuľka 41.** Mann–Whitneyho test pre jednotlivé pásma: AD vs. CN

| Pásmo | Medián AD (%) | Medián CN (%) | *U* | *z* | *p* (Bonferroni) | *r* |
|:--|--:|--:|--:|--:|--:|--:|
| delta | 81,23 | 79,06 | 655 | 1,76 | 0,322 | 0,22 |
| theta | 10,13 | 9,04 | 828 | 4,04 | **< 0,001** | 0,50 |
| alfa | 3,28 | 6,44 | 226 | −3,91 | **< 0,001** | 0,48 |
| beta | 2,83 | 3,54 | 291 | −3,05 | **0,009** | 0,38 |

*Pozn.: Kladné z znamená vyššie hodnoty v skupine AD. Presné p (Bonferroni): theta 0,0002; alfa 0,0004.*

> Skupina AD má významne viac thety a menej alfy a bety ako skupina CN. Pri thete a alfe je efekt veľký (*r* = 0,50 a 0,48), pri bete stredný (*r* = 0,38). Delta je v skupine AD tiež vyššia, rozdiel však po korekcii nie je významný (*p* = 0,322). Rovnaké poradie pásiem ukazuje aj Welchov *t* v Tabuľke 39: najväčšie *t*² majú theta a alfa. Výkon sa teda presúva hlavne z alfy do thety, čo je presne zmena, ktorú vyjadruje pomer theta/alfa v hypotéze H1.

> **Záver H2.** H₀ sa zamieta. Spektrálny profil skupiny AD sa od skupiny CN líši (*p* < 0,001) a výsledok platí aj bez odľahlej hodnoty. Rozdiel tvorí posun výkonu z rýchlejších pásiem alfa a beta do pomalšieho pásma theta, čo zodpovedá spomaleniu EEG pri Alzheimerovej chorobe [4].

### Korelačná analýza

_[doplniť: korelácie medzi príznakmi a so skóre MMSE (Spearman, pozor na strop MMSE u CN)]_

### Analýza hlavných komponentov

_[doplniť: štandardizácia, počet komponentov, záťaže, graf skóre podľa skupín]_

### Faktorová analýza

_[doplniť: KMO, Bartlettov test, počet faktorov, rotácia varimax, interpretácia faktorov]_

### Zhluková analýza

_[doplniť: metóda, počet zhlukov, zhoda zhlukov s diagnózou]_

### Diskriminačná analýza

_[doplniť: LDF, predpoklady, diskriminačné osi, presnosť]_

### Logistická regresia

_[doplniť: model AD vs. CN (a AD vs. FTD), kovariáty, pomery šancí]_

### Overenie a porovnanie modelov

_[doplniť: krížová validácia po ľuďoch, výber príznakov vo vnútri validácie, porovnanie LDF a logistickej regresie]_

## Časť II – Neurónové siete

### Metódy

_[doplniť: Hopfieldova sieť [2], ukladanie vzorov Hebbovým pravidlom, mazanie synapsií a kompenzácia podľa Horna a kol. [3], mapy mikrostavov z časti I ako uložené vzory]_

### Výsledky

_[doplniť]_

## Diskusia a záver

_[doplniť]_

## Literatúra

1. Chang, J.-W. (2025). EEG microstate differences between Alzheimer’s disease, frontotemporal dementia, and healthy controls using 4 and 7 clustering classes with a ratio approach. *Medicina*, 61(11), 1917. [https://doi.org/10.3390/medicina61111917](https://doi.org/10.3390/medicina61111917)
2. Hopfield, J. J. (1982). Neural networks and physical systems with emergent collective computational abilities. *Proceedings of the National Academy of Sciences*, 79(8), 2554–2558. [https://doi.org/10.1073/pnas.79.8.2554](https://doi.org/10.1073/pnas.79.8.2554)
3. Horn, D., Ruppin, E., Usher, M., & Herrmann, M. (1993). Neural network modeling of memory deterioration in Alzheimer’s disease. *Neural Computation*, 5(5), 736–749.
4. Jeong, J. (2004). EEG dynamics in patients with Alzheimer’s disease. *Clinical Neurophysiology*, 115(7), 1490–1505. [https://doi.org/10.1016/j.clinph.2004.01.001](https://doi.org/10.1016/j.clinph.2004.01.001)
5. Lindau, M., Jelic, V., Johansson, S.-E., Andersen, C., Wahlund, L.-O., & Almkvist, O. (2003). Quantitative EEG abnormalities and cognitive dysfunctions in frontotemporal dementia and Alzheimer’s disease. *Dementia and Geriatric Cognitive Disorders*, 15(2), 106–114. [https://doi.org/10.1159/000067973](https://doi.org/10.1159/000067973)
6. Das, S., Mdawar, B., Diaconescu, A., Hill, A. T., Desarkar, P., Ma, C., Zrenner, C., De Luca, V., Zomorrodi, R., & Rajji, T. K. (2026). Electroencephalogram microstates in Alzheimer’s dementia and mild cognitive impairment: A systematic review and meta-analysis. *Clinical Neurophysiology*, 187, 2111856. [https://doi.org/10.1016/j.clinph.2026.2111856](https://doi.org/10.1016/j.clinph.2026.2111856)
7. Miltiadous, A., Tzimourta, K. D., Afrantou, T., Ioannidis, P., Grigoriadis, N., Tsalikakis, D. G., Angelidis, P., Tsipouras, M. G., Glavas, E., Giannakeas, N., & Tzallas, A. T. (2023). A dataset of scalp EEG recordings of Alzheimer’s disease, frontotemporal dementia and healthy subjects from routine EEG. *Data*, 8(6), 95. [https://doi.org/10.3390/data8060095](https://doi.org/10.3390/data8060095)
8. Miltiadous, A. a kol. (2026). *A dataset of EEG recordings from: Alzheimer's disease, Frontotemporal dementia and Healthy subjects* (verzia 1.0.9; dataset). OpenNeuro. [https://doi.org/10.18112/openneuro.ds004504.v1.0.9](https://doi.org/10.18112/openneuro.ds004504.v1.0.9)
9. Michel, C. M., & Koenig, T. (2018). EEG microstates as a tool for studying the temporal dynamics of whole-brain neuronal networks: A review. *NeuroImage*, 180, 577–593. [https://doi.org/10.1016/j.neuroimage.2017.11.062](https://doi.org/10.1016/j.neuroimage.2017.11.062)
10. Krishnamoorthy, K., & Yu, J. (2004). Modified Nel and Van der Merwe test for the multivariate Behrens–Fisher problem. *Statistics & Probability Letters*, 66(2), 161–169. [https://doi.org/10.1016/j.spl.2003.10.012](https://doi.org/10.1016/j.spl.2003.10.012)
