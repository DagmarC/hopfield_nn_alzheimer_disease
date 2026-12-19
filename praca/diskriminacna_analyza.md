### Diskriminačná analýza

**Cieľ.** Zistí sa, ako dobre dve premenné spolu odlíšia skupiny: pomer theta/alfa (H1) a trvanie mikrostavu B (H3). Porovnajú sa dvojice AD–CN a AD–FTD.

Diskriminačná analýza spojí obe premenné do jedného čísla, **skóre D**:

$$D = b_1 \cdot \theta/\alpha + b_2 \cdot B - c$$

Ak vyjde D > 0, človek sa zaradí do skupiny AD, ak D < 0, do druhej skupiny. Treba teda zistiť tri čísla: váhy $b_1$, $b_2$ a hranicu $c$. Na to stačia priemery skupín a matica S.

**Krok 1: priemery a matica S.** Matica S je kovariančná matica, rovnaká ako pri predpokladoch testu H2 (Tabuľka 35), len pre dve premenné. Je to tabuľka 2 × 2:

- na diagonále sú rozptyly θ/α ($s_{11}$) a B ($s_{22}$), teda ako veľmi sa ľudia v skupine líšia od priemeru svojej skupiny;
- mimo diagonály je kovariancia $s_{12}$, ktorá hovorí, či sa θ/α a B menia spolu.

Vypočíta sa najprv v každej skupine zvlášť. Potom sa obe skupiny spoja do **spoločnej S** ako vážený priemer s váhami n − 1:

$$S = \frac{35 \cdot S_{AD} + 28 \cdot S_{CN}}{63}$$

**Tabuľka 57.** Vstupy diskriminačnej analýzy AD oproti CN

| | AD (n = 36) | CN (n = 29) | Rozdiel AD − CN / spoločná S |
|:--|--:|--:|--:|
| Priemer θ/α | 2,974 | 1,615 | $d_1$ = 1,359 |
| Priemer B (ms) | 71,52 | 62,11 | $d_2$ = 9,409 |
| Rozptyl θ/α | 1,282 | 0,636 | $s_{11}$ = 0,995 |
| Rozptyl B | 162,09 | 39,81 | $s_{22}$ = 107,75 |
| Kovariancia θ/α a B | 4,601 | −2,965 | $s_{12}$ = 1,238 |

*Pozn.: Posledný stĺpec: v prvých dvoch riadkoch rozdiel priemerov, v ďalších troch spoločná S. Napríklad $s_{11}$ = (35 · 1,282 + 28 · 0,636) / 63 = 0,995. Čísla sú zaokrúhlené, výpočet prebehol s presnými hodnotami.*

> S slúži ako „mierka“. Rozdiel priemerov sám osebe nestačí: rozdiel 1,36 v θ/α znamená veľa, lebo rozptyl θ/α je len 0,995. Rozdiel 9,4 ms v B je relatívne menší, lebo rozptyl B je 107,75.

**Krok 2: váhy b.** Keby premenné spolu nesúviseli, váha by bola rozdiel priemerov delený rozptylom:

- $b_1$ = 1,359 / 0,995 = 1,37;
- $b_2$ = 9,409 / 107,75 = 0,087.

Kovariancia 1,238 je však kladná, takže obe premenné nesú čiastočne tú istú informáciu. Váhy sa preto o kus zmenšia. Presný výpočet (inverzia matice 2 × 2) vyzerá takto:

$$\det S = s_{11} s_{22} - s_{12}^2 = 0{,}995 \cdot 107{,}75 - 1{,}238^2 = 105{,}63$$

$$b_1 = \frac{s_{22} d_1 - s_{12} d_2}{\det S} = \frac{107{,}75 \cdot 1{,}359 - 1{,}238 \cdot 9{,}409}{105{,}63} = \frac{146{,}43 - 11{,}65}{105{,}63} = 1{,}276$$

$$b_2 = \frac{s_{11} d_2 - s_{12} d_1}{\det S} = \frac{0{,}995 \cdot 9{,}409 - 1{,}238 \cdot 1{,}359}{105{,}63} = \frac{9{,}36 - 1{,}68}{105{,}63} = 0{,}0727$$

**Krok 3: hranica c.** Hranica leží presne v strede medzi priemermi skupín:

- θ/α: (2,974 + 1,615) / 2 = 2,294;
- B: (71,52 + 62,11) / 2 = 66,81.

Človek s hodnotami presne v strede má mať D = 0:

$$c = 1{,}276 \cdot 2{,}294 + 0{,}0727 \cdot 66{,}81 = 2{,}93 + 4{,}86 = 7{,}78$$

Výsledná funkcia je:

$$D = 1{,}276 \cdot \theta/\alpha + 0{,}0727 \cdot B - 7{,}78$$

*Príklad: sub-001 (AD) má θ/α = 4,13 a B = 60,2 ms.* D = 1,276 · 4,13 + 0,0727 · 60,2 − 7,78 = 5,27 + 4,38 − 7,78 = **1,87**. Keďže D > 0, zaradí sa do AD, a to správne.

Na Obrázku 32 je hranica D = 0 prerušovaná čiara a znak „+“ je stred medzi priemermi skupín.

![Obrázok 32](../figures/ldf_hranice.png)

**Obrázok 32.** Pomer theta/alfa a trvanie mikrostavu B pre každého človeka. Vľavo AD oproti CN, vpravo AD oproti FTD. „×“ je priemer skupiny, „+“ je stred medzi priemermi a prerušovaná čiara je hranica D = 0. Prázdny krúžok je človek zaradený do nesprávnej skupiny.

**Krok 4: test.** Či sa skupiny v skóre D naozaj líšia, overí Wilksova lambda (Λ).

- H₀: skupiny AD a CN majú rovnaké priemery θ/α a B,
- H₁: priemery sa líšia.

Λ je podiel rozptylu D, ktorý ostáva vnútri skupín: čím bližšie k 0, tým lepšie sú skupiny oddelené. Vyšlo Λ = 0,619, χ²(2) = 29,77, p < 0,001, takže H₀ sa zamieta.

**Krok 5: zaradenie.** Každý človek sa zaradí podľa znamienka svojho D.

**Tabuľka 58.** Zaradenie ľudí podľa D, AD oproti CN

| Skutočná skupina | Zaradený do AD | Zaradený do CN | Spolu | Správne |
|:--|--:|--:|--:|--:|
| AD | **25** | 11 | 36 | 69,4 % |
| CN | 4 | **25** | 29 | 86,2 % |
| Spolu | 29 | 36 | 65 | **76,9 %** |

*Pozn.: Hádanie „všetci sú AD“ by dalo 36 / 65 = 55,4 %. Pri krížovom overení (každý človek sa zaradí funkciou vypočítanou bez neho) vychádza tiež 76,9 %.*

> Dve premenné spolu správne zaradia 50 z 65 ľudí, o 21,5 percentuálneho bodu viac ako hádanie. Zdravých rozpozná funkcia lepšie (86,2 %) ako chorých s AD (69,4 %). Jedenásť ľudí s AD má θ/α aj B podobné zdravým, preto ležia vľavo od hranice (Obrázok 32 vľavo, prázdne červené krúžky).

**AD oproti FTD.** Postup je rovnaký, mení sa len druhá skupina:

$$S = \frac{35 \cdot S_{AD} + 22 \cdot S_{FTD}}{57}$$

**Tabuľka 59.** Porovnanie diskriminačnej analýzy pre dvojice AD–CN a AD–FTD

| | AD–CN | AD–FTD |
|:--|--:|--:|
| Rozdiel priemerov θ/α ($d_1$) | 1,359 | 0,377 |
| Rozdiel priemerov B ($d_2$, ms) | 9,409 | 4,047 |
| Spoločná S ($s_{11}$; $s_{22}$; $s_{12}$) | 0,995; 107,75; 1,238 | 1,106; 149,41; 2,542 |
| $\det S$ | 105,63 | 158,74 |
| $b_1$; $b_2$ | 1,276; 0,0727 | 0,290; 0,0221 |
| Stred (θ/α; B) | 2,294; 66,81 | 2,785; 69,49 |
| $c$ | 7,78 | 2,35 |
| D pre sub-001 | 1,87 | 0,19 |
| Wilksova Λ; χ²(2); p | 0,619; 29,77; < 0,001 | 0,953; 2,68; 0,262 |
| Správne zaradených | **76,9 %** | 57,6 % |
| Hádanie „všetci sú AD“ | 55,4 % | 61,0 % |

*Pozn.: Pri AD–FTD sa správne zaradí 21 z 36 ľudí s AD (58,3 %) a 13 z 23 ľudí s FTD (56,5 %).*

> Medzi AD a FTD sú rozdiely priemerov malé (0,377 a 4,0 ms) a rozptyly v S sú väčšie ako pri AD–CN. Váhy b preto vyšli približne štyrikrát menšie a väčšina ľudí má D blízko nuly. Napríklad sub-001 má 0,19 namiesto 1,87. Na Obrázku 32 vpravo sa zelené a červené body takmer celé prekrývajú. Λ = 0,953 je blízko 1, H₀ sa nezamieta (p = 0,262) a úspešnosť 57,6 % je dokonca nižšia ako hádanie (61,0 %).

> **Záver.** Pomer theta/alfa a trvanie mikrostavu B spolu dobre oddelia ľudí s AD od zdravých: správne sa zaradí 76,9 % ľudí, pričom hádanie dá 55,4 %. Ľudí s AD od ľudí s FTD tieto dve premenné neoddelia, lebo ich priemery sú v oboch skupinách takmer rovnaké.
