### Logistická regresia

**Cieľ.** Zistí sa, ako pomer theta/alfa a trvanie mikrostavu B ovplyvňujú pravdepodobnosť, že človek patrí do skupiny AD, aj keď sa zohľadní vek a pohlavie. Porovnajú sa dvojice AD–CN a AD–FTD.

Logistická regresia rieši tú istú úlohu ako diskriminačná analýza, ale inou cestou. Nepotrebuje maticu S ani predpoklad normality. Každému človeku vypočíta **skóre** (súčet premenných vynásobených koeficientmi) a skóre prevedie na **pravdepodobnosť** P, že má AD:

$$\text{skóre} = b_0 + b_1 \cdot \theta/\alpha + b_2 \cdot \tfrac{B}{10} + b_3 \cdot \text{vek} + b_4 \cdot \text{žena}, \qquad P = \frac{1}{1 + e^{-\text{skóre}}}$$

Krivka P má tvar písmena S (Obrázok 33). Skóre 0 zodpovedá P = 0,5, vysoké kladné skóre P blízko 1 a vysoké záporné skóre P blízko 0. Ak P > 0,5, človek sa zaradí do AD.

Premenné v modeli:

- trvanie B je delené 10, takže koeficient platí pre predĺženie o 10 ms;
- vek sa zadáva v rokoch;
- „žena“ je 1 pre ženu a 0 pre muža.

Vek a pohlavie sú v modeli preto, lebo skupiny sa v nich líšia. V skupine AD je 24 z 36 žien (67 %), v CN 11 z 29 (38 %) a vo FTD 9 z 23 (39 %). Priemerný vek je AD 66,4, CN 67,9 a FTD 63,7 roka.

Koeficienty sa odhadnú metódou maximálnej vierohodnosti, teda tak, aby model dal skutočným AD čo najvyššie P a ostatným čo najnižšie. Výsledok sa číta cez **pomer šancí** (OR = $e^{b}$). Šanca je P / (1 − P). OR hovorí, koľkokrát sa šanca na AD zmení, keď premenná vzrastie o 1 jednotku a ostatné premenné ostanú rovnaké. OR = 1 znamená žiadny vplyv.

Pre každý koeficient sa testuje (Waldov test):

- H₀: koeficient je 0 (OR = 1), premenná nemá vplyv,
- H₁: koeficient nie je 0.

Pre celý model sa použije test pomerom vierohodností (LR):

- H₀: všetky koeficienty okrem $b_0$ sú 0, model nie je lepší ako hádanie,
- H₁: aspoň jeden koeficient nie je 0.

**Tabuľka 60.** Koeficienty logistickej regresie (závislá premenná: 1 = AD)

| Premenná | AD–CN: b | p | OR (95 % IS) | AD–FTD: b | p | OR (95 % IS) |
|:--|--:|--:|--:|--:|--:|--:|
| Konštanta $b_0$ | −10,52 | 0,057 | | −5,40 | 0,077 | |
| θ/α (+1) | 1,594 | **< 0,001** | **4,92** (1,94–12,48) | 0,372 | 0,208 | 1,45 (0,81–2,59) |
| B (+10 ms) | 1,448 | **0,017** | **4,25** (1,30–13,97) | 0,157 | 0,517 | 1,17 (0,73–1,88) |
| Vek (+1 rok) | −0,039 | 0,485 | 0,96 (0,86–1,07) | 0,049 | 0,185 | 1,05 (0,98–1,13) |
| Žena | 1,330 | 0,069 | 3,78 (0,90–15,85) | 1,050 | 0,069 | 2,86 (0,92–8,88) |
| LR test celého modelu | χ²(4) = 38,00 | **< 0,001** | | χ²(4) = 8,26 | 0,082 | |

*Pozn.: Tučne sú p < 0,05 a OR, ktorých 95 % interval spoľahlivosti (IS) neobsahuje 1. Bez veku a pohlavia vychádza pri AD–CN OR pre θ/α 4,30 a pre B 3,55, teda podobne.*

> **AD oproti CN.** Keď θ/α vzrastie o 1, šanca na AD sa zväčší 4,9-krát. Keď sa mikrostav B predĺži o 10 ms, šanca sa zväčší 4,3-krát. Obe premenné sú významné aj po zohľadnení veku a pohlavia, takže ich vplyv nie je spôsobený tým, že v skupine AD je viac žien. Vek vplyv nemá (OR 0,96; p = 0,485). Pohlavie je na hranici významnosti (p = 0,069).

*Príklad: sub-001* (AD, žena, 57 rokov, θ/α = 4,13, B = 60,2 ms):

$$\text{skóre} = -10{,}52 + 1{,}594 \cdot 4{,}13 + 1{,}448 \cdot 6{,}02 - 0{,}039 \cdot 57 + 1{,}330 \cdot 1 = -10{,}52 + 6{,}59 + 8{,}72 - 2{,}23 + 1{,}33 = 3{,}88$$

$$P = \frac{1}{1 + e^{-3{,}88}} = 0{,}98$$

P > 0,5, preto sa zaradí do AD, a to správne.

![Obrázok 33](../figures/logit_krivka.png)

**Obrázok 33.** Skóre logistickej regresie (os x) a pravdepodobnosť AD (os y). Čierna krivka je P = 1 / (1 + e^(−skóre)). Body na krivke sú jednotliví ľudia. Body hore (AD) a dole (CN alebo FTD) ukazujú skutočnú skupinu. Prázdny krúžok je človek zaradený do nesprávnej skupiny.

**Tabuľka 61.** Zaradenie ľudí podľa logistickej regresie (P > 0,5 → AD)

| Dvojica | Skutočná skupina | Zaradený do AD | Zaradený do druhej | Správne |
|:--|:--|--:|--:|--:|
| AD–CN | AD (n = 36) | **28** | 8 | 77,8 % |
| | CN (n = 29) | 4 | **25** | 86,2 % |
| | spolu | | | **81,5 %** |
| AD–FTD | AD (n = 36) | **29** | 7 | 80,6 % |
| | FTD (n = 23) | 15 | **8** | 34,8 % |
| | spolu | | | 62,7 % |

*Pozn.: Hádanie „všetci sú AD“ dá pri AD–CN 55,4 % a pri AD–FTD 61,0 %. Pri krížovom overení (každý človek sa zaradí modelom odhadnutým bez neho) vychádza AD–CN 80,0 % a AD–FTD 59,3 %.*

> **AD oproti FTD.** Žiadna premenná nie je významná a LR test celého modelu tiež nie (p = 0,082), takže H₀ sa nezamieta. Model väčšinu ľudí s FTD zaradí do AD: správne zaradí len 8 z 23. Celková úspešnosť 62,7 % je takmer rovnaká ako hádanie (61,0 %). Na Obrázku 33 vpravo majú takmer všetci ľudia skóre medzi −1 a 2, teda P medzi 0,25 a 0,9, a model si nie je istý.

> **Záver.** Logistická regresia potvrdzuje výsledok diskriminačnej analýzy. Vyšší pomer theta/alfa a dlhší mikrostav B výrazne zvyšujú šancu, že ide o AD a nie o zdravého človeka (OR 4,9 a 4,3), aj po zohľadnení veku a pohlavia. Správne sa zaradí 81,5 % ľudí. Ľudí s AD od ľudí s FTD tieto premenné neodlíšia.
