# Checkpoint – semestrálna práca (časť I)

Stav: hypotézy H1–H4 sú hotové. Posledný opravený súbor je `praca_upravena2.md`, do ktorého treba vložiť ešte kúsky H3 a H4.
Ďalšie číslo: **Tabuľka 46**, **Obrázok 25**.

## Hotovo

| Kapitola | Obsah | Tabuľky | Obrázky |
|:--|:--|:--|:--|
| Úvod, výskumné otázky | OT1–OT4, hypotézy H1–H4 | – | – |
| Dataset, účastníci | vek, MMSE, pohlavie; ANOVA, χ², Mann–Whitney | 1–7 | 1 |
| Epochy | 4 s, prekryv 50 %, prah medián + 3·MAD | 8–12 | 2 |
| Výkon v pásmach | Welch, Hann, absolútny a relatívny výkon | 13–15 | 3–6 |
| Oblasti hlavy | 5 oblastí × 5 pásiem | 16–17 | 7 |
| Mikrostavy | GFP, k-means, GEV, mapy A–D, back-fitting, parametre | 18–29 | 8–14 |
| 2.5 Popisná štatistika a kontrola dát | normalita, odľahlé hodnoty, logit, Boxov M, Mahalanobis, výber testov | 30–36 | 15–20 |
| 2.6 H1 theta/alfa | Kruskal–Wallis + párovo | 37–38 | 21 |
| 2.6 H2 spektrálny profil | Welch t, Hotelling T² (nerovnaké matice), Mann–Whitney | 39–41 | 22 |
| 2.6 H3 trvanie B | Kruskal–Wallis + párovo | 42–43 | 23 |
| 2.7 H4 B a MMSE | Spearman | 44–45 | 24 |

## Výsledky hypotéz

| Hypotéza | Výsledok | H₀ |
|:--|:--|:--|
| H1 pomer theta/alfa | H(2) = 24,87; p < 0,001; ε² = 0,29. CN < AD aj CN < FTD; AD = FTD | zamieta sa |
| H2 profil AD vs. CN | T² = 46,36; F(4; 57,1) = 11,01; p < 0,001; theta ↑, alfa ↓, beta ↓ | zamieta sa |
| H3 trvanie B | H(2) = 9,07; p = 0,011; ε² = 0,10. Významne len CN < AD | zamieta sa |
| H4 B a MMSE | ρ = −0,13; p = 0,334 | nezamieta sa |

## Zostáva

**OT4 – prieskumná časť (štruktúra príznakov)**
1. Analýza hlavných komponentov (PCA): štandardizácia, počet komponentov, záťaže, graf skóre podľa skupín.
2. Faktorová analýza: KMO, Bartlettov test, počet faktorov, varimax, interpretácia.
3. Zhluková analýza: metóda, počet zhlukov, zhoda zhlukov s diagnózou.

**OT3 – rozlíšenie skupín**

4. Diskriminačná analýza (LDF): predpoklady, diskriminačné osi, presnosť.
5. Logistická regresia: AD vs. CN (a AD vs. FTD), s vekom a pohlavím ako kovariátmi (pohlavie sa medzi skupinami líši), pomery šancí.
6. Overenie a porovnanie modelov: krížová validácia, porovnanie s hádaním (55 % AD vs. CN, 61 % AD vs. FTD).

**Dokončenie**

7. Diskusia a záver: H4 nepotvrdila Changa; AD vs. FTD sa nelíšia; obmedzenia (pohlavie, malé n, celá hlava).
8. Abstrakt.
9. Záverečná kontrola: číslovanie tabuliek a obrázkov, odkazy, literatúra (DOI pri Hornovi a kol.).

**Mimo tohto dokumentu:** Časť II – Hopfieldova sieť.

## Súbory

- Text: `praca/praca_upravena2.md` (+ kúsky H3 a H4 z chatu)
- Obrázky: `figures/` (do `korelacia_H4.png`)
- Dáta: `nb1/vystupy/` (`hlavne_premenne.csv`, `vykon_rel.csv`, `mikrostavy_parametre.csv`, `participants_clean.csv`)
- Notebook: `01_AVD_projekt.ipynb`, bunky dopĺňa autorka z kúskov
