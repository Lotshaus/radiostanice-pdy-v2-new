# Rádiovky Poděbrady — 1923

Jednostránkový moderní web o poděbradské radiotelegrafické stanici podle článku
z časopisu *Radioamatér* (č. 15, ročník 1, 1923).

**Web:** https://lotshaus.github.io/radiostanice-pdy-v2-new/

## Obsah stránky

- historie stavby stanice v poděbradských mokřinách,
- technické parametry a čísla (150 m stožáry, výkon vysílačů),
- vysílače a spojení,
- odkazy na původní zdroje.

## Technologie

- jediný soubor `index.html` (HTML, vlastní CSS, pár řádků JS),
- bez knihoven a skriptů z CDN, jen písma z Google Fonts (Archivo, Literata),
- vzhled modráku, tedy inženýrského výkresu z doby stavby: nárys antény v měřítku
  podle rozměrů z článku, půdorys protiváhy, razítko výkresu,
- akcent v barvě měděnky (zoxidované mědi, jako protiváha ve vlhké zemi),
- jediná animace: výkres se při načtení jednou narýsuje; při omezení pohybu
  (`prefers-reduced-motion`) se zobrazí rovnou hotový,
- responzivní pro mobil i počítač.

## Nasazení

GitHub Pages z větve `main`, kořenová složka. Stačí upravit `index.html`
a pushnout.

## Zdroj

Text vychází z dobového článku z roku 1923, zkráceného a upraveného pro web.
Zpracování vzniklo s pomocí AI.
