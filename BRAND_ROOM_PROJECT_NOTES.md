# BRAND ROOM — beleške za nastavak projekta

Poslednje ažuriranje: 13. decembar 2026.

## Projekat i adrese
- Brend: **BRAND ROOM** — premium online multibrand butik.
- Instagram: **@brandroom.rs**.
- Javni sajt: **https://brand-room-outlet.onrender.com**.
- Izvorni kod u ovom GitHub repozitorijumu. Hosting: Render, automatsko objavljivanje nije uvek pouzdano; proveriti poslednji live deploy pri svakoj izmeni.
- Vizuelni stil: crno-beli, jednostavan, premium. BRAND ROOM favicon/ikonica je dodat.

## Katalog
- Postojeći katalog ima 29 proizvoda, fotografije, cene, veličine i kategorije.
- Ne izmišljati karakteristike, fotografije, uglove ili dostupne veličine. Proveriti uparivanje slika s artiklima pre konačne prodajne objave.
- Postoji eksperimentalni editor na `/admin.html` koji čuva izmene *samo lokalno* u browseru i izvozi JSON. To NIJE zaštićeni admin sistem niti automatski ažurira javni katalog. Za prave izmene za sve kupce potreban je backend + prijava i trajno skladište.

## Poručivanje — poslednja prihvaćena verzija
- Kupac bira artikal i veličinu pa pravi listu za upit.
- Kupac želi da upit stigne u **Instagram DM**, ne na e-mail.
- Trenutno podržan tok: **1. KOPIRAJ PORUKU**, zatim **2. OTVORI INSTAGRAM DM** sa @brandroom.rs preko `https://ig.me/m/brandroom.rs`. Kupac potom nalepi tekst i pritisne Pošalji.
- Tekst upita obuhvata BR šifru, naziv artikla, veličinu, cenu i, gde postoji, link Instagram objave.
- Za mobilne telefone dodat je pokušaj kopiranja kroz selektovanje teksta i rezervni ručni put kada browser blokira clipboard.
- Korisnik bi najradije voleo tok „klikni Pošalji i već upisana poruka u Instagramu“, ali obični Instagram DM deep link **ne podržava pouzdano unapred popunjavanje niti samostalno slanje poruke**. Nikada ne predstavljati to kao već implementirano.

## Instagram brza pitanja
- Razmatrana Instagram FAQ / Ice Breakers opcija sa pitanjima:
  1. Želim da poručim artikal.
  2. Da li imate moj broj?
  3. Koliko košta dostava?
  4. Kako mogu da poručim?
- Korisnik je dozvolio rad na Instagram nalogu, ali dostupne integracije **ne mogu menjati Instagram DM FAQ podešavanja**. FAQ nije uključen. Ako se bude nastavljalo, proveriti Instagram profesionalnu kontrolnu tablu i dostupna FAQ podešavanja.

## Način saradnje i sledeći koraci
- Korisnik želi da sajt ostane kako jeste dok se ne javi sa novim izmenama.
- Raditi direktno na postojećem GitHub repozitorijumu, ne praviti novi sajt.
- Nakon svake izmene proveriti GitHub commit, Render deployment status i po mogućnosti mobilni kupovni tok. Ne tvrditi da je testirano na telefonu bez stvarne provere.
- Sve ostaje u okviru besplatnih opcija gde je moguće, bez nenajavljenih plaćenih servisa.

## BRAND ROOM vizuelni materijal
- Sajt: crno-beli premium identitet.
- Za produkt fotografije/reklame koristiti originalne korisnikove fotografije, svetlo hladno siv studio i uredan prikaz. Ne izmišljati delove proizvoda.
- Ako se prave paketi reklamnih slika: prvo pregled, zatim ZIP sa svakom PNG fotografijom zasebno u punoj rezoluciji, u skladu s dogovorenim šablonom.


## Potvrđeno 13.12.2026 — identitet i logo sajta (najnovije)
- Korisnik je odobrio da na javnom sajtu stoji **minimalni providni srebrni BR logo** (stilizovani srebrni talas), diskretno usklađen sa crno-belim premium identitetom.
- U fajlu `brand-room-wave.svg` dodat je providni vektorski talasasti znak.
- U `index.html` i `style.css` znak je dodat u zaglavlje pored natpisa BRAND ROOM i na tamni hero deo iznad slogana „STIL KOJI PRAVI RAZLIKU“. Mobilni prikaz ima manje dimenzije.
- `favicon.svg` je promenjen da prikazuje srebrni talasasti znak u ikoni browsera. Ako se favicon odmah ne pojavi, verovatno je keš browsera.
- Poslednja potvrđena verzija Render deployment-a: `dep-dcf02k7f3r2c73f8u69g`, status **live** 13.12.2026 u 02:22 UTC+1 prema tadašnjem toku. Kanonska adresa sajta i dalje `https://brand-room-outlet.onrender.com`.
- Korisnik je nakon objavljivanja rekao: „dobro zapamti sve“. Ovo je trajni podsetnik za nastavak projekta. Ne menjati postojeći izgled ili tok poručivanja bez novog zahteva.
