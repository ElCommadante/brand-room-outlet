# BRAND ROOM — online katalog

Ovaj statički sajt je besplatan i ne prikuplja podatke niti obrađuje naplatu. Porudžbine se šalju u Instagram DM.

## Sadržaj

- `index.html`, `style.css`, `app.js`: sajt, dizajn i funkcije
- `images/part-XX.js`: optimizovane fotografije preuzete iz originalnog lokalnog kataloga, bez generisanja novih proizvoda
- 29 modela iz prethodnog kataloga; cene i veličine su preuzete iz originalnih Instagram opisa
- 9 uparivanja fotografija je potvrđeno; ostalih 20 označeno kao „Slika za potvrdu“ do ručne provere

## Provera i izmene

Dopuni adresu sajta sa `?review=1`, na primer `https://primer.vercel.app/?review=1`, pa otvori `PROVERA SLIKA` u levom donjem uglu. Izmene se **pamte samo u tvom pregledaču**; ne ažuriraju slike za ostale posetioce. Da bi izmena važila za sve, treba ažurirati `imageIndex` u `app.js` i ponovo objaviti sajt.

Za izmenu ponude i cena menjaj `originalProducts` u `app.js`. Ako se menjaju fotografije, potrebno je ažurirati JS delove u `images/`.

## Objavljivanje

Pogodno za GitHub Pages ili Vercel statički hosting (bez potrebe za npm buildom). Fajl `index.html` treba da bude u korenu repozitorijuma. Na Vercelu odabrati `Framework Preset: Other`.