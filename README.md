# Rádiovky Poděbrady — 1923

Jednostránkový web o poděbradské radiotelegrafické stanici podle dobových článků
z časopisů *Radioamatér* (č. 15, ročník 1, 1923) a *Radio telegrafie a telefonie*
(únor 1931).

**Web:** https://lotshaus.github.io/radiostanice-pdy-v2-new/

## Obsah stránky

- historie stavby stanice v poděbradských mokřinách,
- technické parametry a čísla (150 m stožáry, výkon vysílačů),
- vysílače a spojení,
- přímé spojení s New Yorkem v roce 1931,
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

## Zdroje

- [Radio-Poděbrady, Radioamatér č. 15, 1923](https://www.radiosvet.wz.cz/podebr23/podebr23.html)
- [Vysílací stanice v Poděbradech, Radio telegrafie a telefonie, únor 1931](https://www.radiosvet.wz.cz/podebrady/podebrady.html)

Texty jsou pro web zkrácené a upravené. Zpracování vzniklo s pomocí AI.
