# Lineárna diskriminačná funkcia (LDF) – príklad na skúšku

*Poznámky na skúšku, nie sú súčasťou práce. Dáta sú zo súboru ds004504 (AD = Alzheimerova choroba, CN = zdraví ľudia).*

## Na čo LDF slúži

Diskriminačná analýza **pozná diagnózu**: zo známych pacientov a zdravých ľudí odvodí **pravidlo**, podľa ktorého sa dá zaradiť aj nový človek. Tým sa líši od zhlukovej analýzy, ktorá o diagnóze nič nevie a skupiny hľadá sama.

Každý človek je bod v rovine (pomer theta/alfa, trvanie mikrostavu B). LDF hľadá taký **smer pohľadu**, teda takú kombináciu premenných, pri ktorom sú priemery skupín od seba čo najďalej v porovnaní s rozptylom vnútri skupín.

| Pohľad (celé dáta, 36 AD a 29 CN) | Vzdialenosť priemerov skupín | Správne zaradených |
|:--|--:|--:|
| len pomer theta/alfa | 1,36 SD | 75,4 % |
| len trvanie B | 0,91 SD | 66,2 % |
| **LDF (obe premenné naraz)** | **1,55 SD** | **76,9 %** |

LDF dáva najväčšiu vzdialenosť priemerov zo všetkých možných kombinácií dvoch premenných.

![Projekcie](../figures/ldf_vysvetlenie.png)

---

## Malý príklad: 3 pacienti s AD a 3 zdraví

Hodnoty sú skutočné, len zaokrúhlené (theta/alfa na 1 desatinné miesto, trvanie B na celé ms).

![Príklad](../figures/ldf_priklad.png)

### Krok 1 – vstupné údaje a priemery

| | Skupina | theta/alfa (x₁) | trvanie B v ms (x₂) |
|:--|:--|--:|--:|
| sub-004 | AD | 4,1 | 76 |
| sub-008 | AD | 3,3 | 85 |
| sub-002 | AD | 1,3 | 61 |
| **priemer AD** | | **2,9** | **74** |
| sub-041 | CN | 1,9 | 59 |
| sub-040 | CN | 1,1 | 68 |
| sub-044 | CN | 0,9 | 50 |
| **priemer CN** | | **1,3** | **59** |

**Rozdiel priemerov** (AD − CN): theta/alfa 2,9 − 1,3 = **1,6**, trvanie B 74 − 59 = **15**.

### Krok 2 – odchýlky od priemeru vlastnej skupiny

Každý človek sa porovná s priemerom **svojej** skupiny. Tak sa meria len rozptyl vnútri skupiny, nie rozdiel medzi skupinami.

| | odch. x₁ | odch. x₂ | (odch. x₁)² | (odch. x₂)² | odch. x₁ · odch. x₂ |
|:--|--:|--:|--:|--:|--:|
| sub-004 | 4,1 − 2,9 = 1,2 | 76 − 74 = 2 | 1,44 | 4 | 2,4 |
| sub-008 | 0,4 | 11 | 0,16 | 121 | 4,4 |
| sub-002 | −1,6 | −13 | 2,56 | 169 | 20,8 |
| sub-041 | 1,9 − 1,3 = 0,6 | 59 − 59 = 0 | 0,36 | 0 | 0 |
| sub-040 | −0,2 | 9 | 0,04 | 81 | −1,8 |
| sub-044 | −0,4 | −9 | 0,16 | 81 | 3,6 |
| **súčet** | | | **4,72** | **456** | **29,4** |

### Krok 3 – spoločná kovariančná matica S

Súčty sa vydelia počtom ľudí mínus počet skupín: 6 − 2 = **4**.

$$
S = \begin{pmatrix} 4{,}72/4 & 29{,}4/4 \\ 29{,}4/4 & 456/4 \end{pmatrix}
= \begin{pmatrix} 1{,}18 & 7{,}35 \\ 7{,}35 & 114 \end{pmatrix}
$$

- **1,18** je rozptyl pomeru theta/alfa vnútri skupín.
- **114** je rozptyl trvania B vnútri skupín.
- **7,35** je kovariancia. Je kladná: kto má v rámci svojej skupiny vyšší pomer theta/alfa, má zvyčajne aj dlhší mikrostav B. Najviac k nej prispieva sub-002 (20,8), ktorý je pod priemerom AD v oboch premenných.

Rovnaký výsledok dáva vážený priemer kovariančných matíc skupín, S = (2 · S_AD + 2 · S_CN) / 4, kde S_AD = (2,08; 13,8 / 13,8; 147) a S_CN = (0,28; 0,9 / 0,9; 81).

### Krok 4 – inverzná matica S⁻¹

Pri matici 2 × 2 sa prehodia čísla na diagonále, mimo diagonály sa zmení znamienko a všetko sa vydelí determinantom:

$$\det S = 1{,}18 \cdot 114 - 7{,}35^2 = 134{,}52 - 54{,}02 = 80{,}50$$

$$
S^{-1} = \frac{1}{80{,}50}\begin{pmatrix} 114 & -7{,}35 \\ -7{,}35 & 1{,}18 \end{pmatrix}
= \begin{pmatrix} 1{,}416 & -0{,}091 \\ -0{,}091 & 0{,}0147 \end{pmatrix}
$$

### Krok 5 – koeficienty b = S⁻¹ · (rozdiel priemerov)

$$b_1 = \frac{114 \cdot 1{,}6 - 7{,}35 \cdot 15}{80{,}50} = \frac{182{,}4 - 110{,}25}{80{,}50} = \frac{72{,}15}{80{,}50} = 0{,}896$$

$$b_2 = \frac{-7{,}35 \cdot 1{,}6 + 1{,}18 \cdot 15}{80{,}50} = \frac{-11{,}76 + 17{,}70}{80{,}50} = \frac{5{,}94}{80{,}50} = 0{,}0738$$

**Prečo inverzia.** Keby premenné spolu nesúviseli (kovariancia 0), váha by bola rozdiel priemerov delený rozptylom: b₁ = 1,6 / 1,18 = 1,36 a b₂ = 15 / 114 = 0,13. Premenná, v ktorej sa skupiny líšia viac v porovnaní s jej rozptylom, dostane väčšiu váhu. Kovariancia 7,35 obe váhy zmenší, lebo premenné čiastočne nesú tú istú informáciu a model ju nemá započítať dvakrát.

### Krok 6 – hranica c

Stred medzi priemermi skupín je theta/alfa (2,9 + 1,3)/2 = **2,1** a trvanie B (74 + 59)/2 = **66,5**. Konštanta sa vypočíta tak, aby v tomto bode vyšlo D = 0:

$$c = 0{,}896 \cdot 2{,}1 + 0{,}0738 \cdot 66{,}5 = 1{,}88 + 4{,}91 = 6{,}79$$

$$\boxed{D = 0{,}896 \cdot (\text{theta/alfa}) + 0{,}0738 \cdot (\text{trvanie B}) - 6{,}79}$$

D > 0 znamená zaradenie do AD, D < 0 zaradenie do CN.

### Krok 7 – skóre D a zaradenie

| | Skupina | Výpočet | D | Zaradenie |
|:--|:--|:--|--:|:--|
| sub-004 | AD | 0,896 · 4,1 + 0,0738 · 76 − 6,79 = 3,68 + 5,61 − 6,79 | **+2,49** | AD ✓ |
| sub-008 | AD | 2,96 + 6,27 − 6,79 | **+2,44** | AD ✓ |
| sub-002 | AD | 1,17 + 4,50 − 6,79 | **−1,12** | CN ✗ |
| sub-041 | CN | 1,70 + 4,35 − 6,79 | **−0,73** | CN ✓ |
| sub-040 | CN | 0,99 + 5,02 − 6,79 | **−0,79** | CN ✓ |
| sub-044 | CN | 0,81 + 3,69 − 6,79 | **−2,29** | CN ✓ |

Správne je zaradených 5 zo 6 ľudí. Chybne je zaradený sub-002: má diagnózu AD, no jeho EEG vyzerá ako u zdravého (pomer 1,3, trvanie B 61 ms) a leží pri priemere CN.

---

## Rovnaký postup na celých dátach (36 AD, 29 CN)

Postup je rovnaký, len sa delí 63 (= 65 − 2) namiesto 4.

| Krok | Malý príklad (6 ľudí) | Celé dáta (65 ľudí) |
|:--|:--|:--|
| rozdiel priemerov | (1,6; 15) | (1,359; 9,409) |
| matica S | (1,18; 7,35 / 7,35; 114) | (0,995; 1,238 / 1,238; 107,75) |
| koeficienty b | 0,896 a 0,0738 | 1,276 a 0,0727 |
| konštanta c | 6,79 | 7,78 |
| správne zaradených | 5 zo 6 | 50 z 65 (76,9 %) |

Váha trvania B je v oboch prípadoch takmer rovnaká. Pri theta/alfa sa váha líši viac, lebo šesť ľudí na presný odhad nestačí.

## Čo si zapamätať

1. **Vstup:** priemery skupín a spoločná kovariančná matica S (rozptyly a kovariancie vnútri skupín).
2. **Koeficienty:** b = S⁻¹ · (rozdiel priemerov), teda rozdiel skupín „delený“ rozptylom a očistený o spoločnú informáciu premenných.
3. **Hranica:** D = 0 v strede medzi priemermi skupín; znamienko D určuje skupinu.
4. **Predpoklady:** normalita v skupinách a rovnaké kovariančné matice (Boxov M test). Pri ich porušení LDF zvyčajne stále zaraďuje rozumne.
5. **Významnosť:** Wilksova Λ = |W| / |T| je podiel variability, ktorý skupiny nevysvetlia. Na celých dátach Λ = 0,619, χ²(2) = 29,77, p < 0,001.
6. **Presnosť** vypočítaná na tých istých ľuďoch je nadhodnotená. Skutočnú presnosť ukáže až krížová validácia, teda ľudia, ktorí pri výpočte neboli.
7. **Súvis s Hotellingovým T²:** obe metódy používajú tú istú spoločnú maticu S. T² sa pýta „líšia sa skupiny?“, LDF „ako ich najlepšie rozlíšiť?“.
