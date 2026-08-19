# Stomatološka ordinacija — sajt

Statični sajt, jedan samostalni fajl.

## Hostovanje na GitHub Pages

1. Napravi repozitorijum i ubaci sadržaj ovog `dist/` foldera u koren (`index.html`, ovaj README, `.nojekyll`).
2. Commit i push na `main`.
3. Settings → Pages → Source: `Deploy from a branch`, Branch: `main`, folder `/ (root)`.
4. Sajt je dostupan na `https://<korisnik>.github.io/<repo>/`.

## Napomene

- `index.html` je samostalan (svi stilovi i skriptovi su ugrađeni). Fotografije se učitavaju sa Higgsfield CDN-a; ako želiš da budu lokalne, skini ih i zameni URL-ove.
- Navigacija radi preko ankera (`#usluge`, `#o-nama`, `#tim`, `#cenovnik`, `#pre-posle`, `#pitanja`, `#kontakt`) — sve je jedna stranica.
- Forma za zakazivanje je demo i ne šalje podatke. Za pravo slanje treba backend ili servis tipa Formspree.
- Podaci (adresa, telefoni, cene, imena doktora) su placeholder — zameni pravim pre objave.
