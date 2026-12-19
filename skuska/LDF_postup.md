# Diskriminačná analýza: postup na skúšku (AD oproti CN)

Dáta: 65 ľudí (AD 36, CN 29). Premenné: pomer theta/alfa (θ/α) a trvanie mikrostavu B (ms).

## Postup v 6 krokoch

| Krok | Čo urobím | Výsledok |
|:--|:--|:--|
| 1 | Vyberiem 2 premenné, v ktorých sa skupiny líšia (testy H1, H3) a nakreslím body | graf θ/α × B |
| 2 | Priemer každej skupiny | AD (2,974; 71,52), CN (1,615; 62,11) |
| 3 | **Stred** = (priemer AD + priemer CN) / 2 | (2,294; 66,81), je to **bod** |
| 4 | Rozdiel priemerov d = AD − CN | d₁ = 1,359, d₂ = 9,409 |
| 5 | Matica **S** a z nej váhy **b** = S⁻¹ · d | b₁ = 1,276, b₂ = 0,0727 |
| 6 | Hranica **c** = b₁·stred₁ + b₂·stred₂ a pravidlo | c = 7,78; D > 0 → AD |

**Pozor:** stred je **bod**, nie čiara. Čiara (hranica) cez tento bod prechádza, ale jej **sklon** určujú až váhy b₁ a b₂, teda matica S. Preto treba S.

## Matica S a výpočet b

![Matica S a váhy b](ldf_postup_S.png)

Ako si to zapamätať:

- **S** = 2 × 2 tabuľka. Na diagonále sú rozptyly (θ/α, B), mimo diagonály kovariancia (či idú spolu).
- Počíta sa v každej skupine zvlášť (odchýlky od priemeru **vlastnej** skupiny). Potom sa spojí: S = (35·S_AD + 28·S_CN) / 63.
- **Inverzia 2 × 2:** ① vymeň diagonálu, ② zmeň znamienka mimo nej, ③ vydeľ det S = s₁₁·s₂₂ − s₁₂².
- **b = S⁻¹ · d:**
  - b₁ = (s₂₂·d₁ − s₁₂·d₂) / det S,
  - b₂ = (s₁₁·d₂ − s₁₂·d₁) / det S.
- Intuícia: b ≈ rozdiel / rozptyl (1,37 a 0,087). Kovariancia to trochu opraví (1,276 a 0,0727).

## Graf: čo nakresliť na tabuľu

![Postup v grafe](ldf_postup_graf.png)

1. **Osi:** x = θ/α, y = B. Body CN (modré) vľavo dole, AD (červené) vpravo hore.
2. **×** priemer CN (1,6; 62), **×** priemer AD (3,0; 71,5). Medzi nimi **+** stred (2,3; 66,8).
3. **Hranica** (D = 0): priamka cez stred. Na nakreslenie stačia 2 body z rovnice B = (7,78 − 1,276·θ/α) / 0,0727:
   - θ/α = 1 → B = 89,5,
   - B = 50 → θ/α = 3,25.

   Priamka klesá: kto má vyšší θ/α, potrebuje kratšie B, aby už bol „AD“.
4. **Pravidlo:**

   D = 1,276·θ/α + 0,0727·B − 7,78

   - D > 0 (vpravo hore od čiary) → AD,
   - D < 0 (vľavo dole) → CN.

   Príklad sub-001 (4,13; 60,2): D = 5,27 + 4,38 − 7,78 = 1,87 → AD, správne.

## Výsledok (na overenie)

- Správne zaradených je 50 z 65 = 76,9 % (AD 25/36, CN 25/29). Hádanie „všetci AD“ dá 55,4 %.
- Wilksova Λ = 0,619, χ²(2) = 29,77, p < 0,001.
