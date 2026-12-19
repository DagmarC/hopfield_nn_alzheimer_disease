# Projekt: Alzheimer, EEG a Hopfieldove siete

Semestrálna práca nad jedným datasetom EEG (AVDAT, Ostravská univerzita, 2026):

- **Časť I – analýza viacrozmerných dát:** ktoré vlastnosti EEG odlišujú AD, FTD a zdravých (CN).
  Kruskalov–Wallisov a Mannov–Whitneyho test, Hotellingov T², Spearmanova korelácia, PCA, zhluková analýza,
  lineárna diskriminačná funkcia, logistická regresia, krížová validácia.
- **Časť II – neurónové siete:** Hopfieldova sieť od nuly, model Alzheimera (mazanie synapsií),
  mikrostavy ako vzory a sieť s váhami z korelácií EEG.

Študijný materiál: https://claude.ai/artifact/VoonbAtFWdsKKkdzhesg3Z

## Štruktúra

```
├── README.md
├── requirements.txt
├── data/                    ← sem patrí dataset ds004504 (necommituje sa, ~5,4 GB)
├── notebooks/
│   ├── 00_priprava_dat.ipynb    ← EEG → tabuľky príznakov, mikrostavy, vstupy pre NN (beží ~1 h)
│   ├── 01_AVD_projekt.ipynb     ← časť I: štatistické testy a viacrozmerné metódy
│   └── 02_NN_projekt.ipynb      ← časť II: Hopfieldove siete
├── vystupy/                 ← výstupy notebooku 00 (a hlavne_premenne.csv z notebooku 01)
├── figures/                 ← obrázky do práce
├── praca/
│   ├── praca_final.md           ← finálna verzia práce (štýl styl.css)
│   └── ...                      ← staršie verzie a podklady
└── skuska/                  ← postup a príklad LDF na skúšku
```

Poradie: **00 → 01 a 02**. Notebooky 01 a 02 čítajú len `vystupy/`, takže ich možno spustiť aj bez datasetu.

## Výstupy notebooku 00 (`vystupy/`)

| Súbor | Obsah | Použije |
|:--|:--|:--|
| `participants_clean.csv` | ID, pohlavie, vek, skupina, MMSE (88 ľudí) | 01, 02 |
| `epochy.csv` | počty epoch, prah, vyradené epochy, strihy | – |
| `vykon_abs.csv`, `vykon_rel.csv` | výkon v 5 pásmach na 19 elektródach | 01 |
| `spektra.npz` | priemerné spektrá | – |
| `oblasti_abs.csv`, `oblasti_rel.csv` | výkon v 5 oblastiach hlavy | 01 |
| `sablony_ludi.npz`, `mikrostavy_ludia.csv` | mapy mikrostavov jednotlivých ľudí | – |
| `mapy_ABCD.npy` | spoločné mapy mikrostavov A–D (4 × 19) | 01, 02 |
| `mikrostavy_parametre.csv` | trvanie, výskyt a pokrytie mikrostavov A–D | 01 |
| `corr_<pásmo>.npy` | korelačné matice 88 × 19 × 19 (delta, theta, alfa, beta, gama) | 02 |
| `mapy_vrcholy.npz` | 1 000 máp z vrcholov GFP na človeka | 02 |
| `kanaly.csv`, `info_19-info.fif` | poradie a poloha elektród, MNE info na mapy hlavy | 02 |

## Dataset

OpenNeuro **ds004504** v1.0.9 (licencia CC0): EEG v pokoji so zatvorenými očami, 19 elektród, 500 Hz,
36 AD / 23 FTD / 29 CN. Používajú sa vyčistené dáta z `derivatives/`. Stiahnutie do `data/ds004504`:

```bash
aws s3 sync --no-sign-request s3://openneuro.org/ds004504 data/ds004504/
```

Povinné citácie: Miltiadous a kol. 2023 (*Data* 8(6):95), DICE-Net (*IEEE Access* 2023),
AHEPA benchmark (*Cognitive Neurodynamics* 2026). Celé záznamy sú v poslednej bunke notebooku 00.

## Knižnice

Python 3.10+, inštalácia: `pip install -r requirements.txt`

| Knižnica | Na čo |
|:--|:--|
| numpy, scipy | výpočty, Welchova metóda, štatistické testy |
| pandas | tabuľky príznakov |
| matplotlib, seaborn | grafy |
| mne | načítanie `.set`, filtrovanie, epochy, mapy hlavy |
| pycrostates | mikrostavy (modifikovaný k-means) |
| statsmodels | logistická regresia s p-hodnotami |
| jupyterlab | notebooky |

Hopfieldova sieť sa programuje v čistom NumPy (bez hotovej knižnice).
