<!-- ODLOŽENÉ: vložiť pod nadpis #### Výkon vo frekvenčných pásmach -->

Pre každú epochu a kanál som vypočítala spektrálnu hustotu výkonu (PSD). Epocha má $N = T \cdot f_s = 4 \cdot 500 = 2000$ vzoriek, takže spektrum má rozlíšenie $\Delta f = f_s / N = 0{,}25$ Hz. Signál $x[n]$ som po odčítaní priemeru vynásobila Hannovým oknom $w[n]$ a vypočítala

$$
P[k] = \frac{2\,\bigl|\sum_{n=0}^{N-1} w[n]\,x[n]\,e^{-i 2\pi k n / N}\bigr|^2}{f_s \sum_{n} w[n]^2}, \qquad f_k = k\,\Delta f .
$$

Spektrá zo všetkých $M$ ponechaných epoch som spriemerovala (Welchova metóda), $\bar P[k] = \frac{1}{M}\sum_{m=1}^{M} P_m[k]$. Absolútny výkon v pásme $[f_1, f_2)$ je plocha pod spektrom a relatívny výkon je jeho podiel z celkového výkonu v rozsahu 1–45 Hz:

$$
P_{\text{pásmo}} = \sum_{f_1 \le f_k < f_2} \bar P[k]\,\Delta f, \qquad
P_{\text{rel}} = \frac{P_{\text{pásmo}}}{P_{1\text{–}45}} .
$$

Použila som pásma delta 1–4 Hz, theta 4–8 Hz, alfa 8–12 Hz, beta 12–25 Hz a gama 25–45 Hz. Hranice theta, alfa a beta zodpovedajú pásmam, ktoré použili autori datasetu vo svojej skoršej štúdii [9]; gamu končím na 45 Hz, lebo vyčistené záznamy sú filtrované do 45 Hz. Deltu začínam od 1 Hz, nie od 0,5 Hz. Vyčistené záznamy totiž obsahujú pod 1 Hz pomalý drift signálu, ktorý tvorí asi polovicu celkového výkonu v rozsahu 0,5–45 Hz, a to rovnako vo všetkých skupinách (medián podielu CN 50,1 %, AD 50,0 %, FTD 49,6 %).

Rozdiel medzi spektrom z jednej epochy a priemerom zo všetkých epoch ukazuje Obrázok 3. Spektrum jednej epochy je veľmi rozkolísané; po spriemerovaní je krivka hladká a dá sa z nej spoľahlivo odčítať výkon v jednotlivých pásmach.

![Spektrum jednej epochy a priemer zo všetkých epoch](../figures/psd_ukazka.png)

**Obrázok 3.** Spektrálna hustota výkonu pre účastníka sub-001 (skupina AD), kanál O1: vľavo z jednej 4-sekundovej epochy, vpravo priemer z 292 ponechaných epoch (Welchova metóda). Farebné pásy vyznačujú pásma delta, theta, alfa, beta a gama; úsek pod 1 Hz (drift) do výpočtu nezahŕňam. Os y je logaritmická. Výkon je sústredený v pásme delta a alfa vrchol okolo 10 Hz takmer chýba, čo zodpovedá spomaleniu EEG pri Alzheimerovej chorobe.
