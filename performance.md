# Suorituskyky

## Mittausolosuhteet

- Selain: Edge InPrivate-tilassa (Chromium 158)
- Network-paneeli: Disable cache päällä, ei kuristusta
- Lighthouse 13.5.0: Navigation-tila, Mobile, vain Performance-kategoria
  (emuloitu Moto G Power, Slow 4G -kuristus)
- Lighthouse ajettiin kolme kertaa, ja taulukossa on mediaani.
- Mitattu julkaistusta osoitteesta https://ville-hipp.github.io/web-kurssi/
- Ennen-mittaus 4.12.2026 klo 8.23–8.25, jälkeen-mittaus 4.12.2026 klo 9.10–9.12

## Etusivu (index.html)

|  | Ennen | Jälkeen |
|---|---|---|
| Siirretty | 1,3 Mt | 34 kt |
| Pyynnöt | 3 | 4 |
| Logo | 1,3 Mt (PNG, 1536 × 1024 px) | 28 kt (WebP, 320 × 213 px) |
| Lighthouse perf. (mediaani) | 100 | 100 |
| LCP (mediaani) | 0,8 s | 1,1 s |
| CLS (pahin ajo) | 0,007 | 0 |

Pyyntöjä on jälkeen-mittauksessa yksi enemmän, koska selain hakee nyt
uuden faviconin (favicon.svg, 2,4 kt).

### Yksittäiset Lighthouse-ajot

| Ajo | Ennen: perf. | Ennen: LCP | Jälkeen: perf. | Jälkeen: LCP |
|---|---|---|---|---|
| 1 | 77 | 7,1 s | 100 | 1,1 s |
| 2 | 100 | 0,8 s | 100 | 1,1 s |
| 3 | 100 | 0,8 s | 100 | 1,1 s |

LCP-elementti oli molemmissa mittauksissa etusivun ensimmäinen
tekstikappale, ei logo.

## Mitä muutin

- Logo 1536 × 1024 px PNG (1,3 Mt) → 320 × 213 px WebP (28 kt). Logo
  näytetään 160 px levyisenä, joten 320 px riittää myös tarkoille näytöille.
- Logon width- ja height-attribuutit 320 × 200 → 320 × 213, jotta ne
  vastaavat kuvan todellista kuvasuhdetta.
- Laiskaa latausta ei lisätty: sivuston ainoa kuva on logo ensimmäisessä
  näkymässä.

## Mikä teki suurimman eron

Logon pienentäminen ja muuntaminen WebP-muotoon teki suurimman eron.
Etusivun siirretty data putosi 1,3 megatavusta noin 34 kilotavuun, eli
noin 97 prosenttia. Etusivu on nyt selvästi alle 1 Mt:n rajan.

Muutos poisti myös pahimman tapauksen. Ennen-mittauksen ensimmäisessä
ajossa LCP oli 7,1 s ja pisteet 77, vaikka muissa ajoissa LCP oli 0,8 s.
Jälkeen-mittauksessa kaikki kolme ajoa antoivat saman tuloksen. Sivun
latautuminen on siis nyt ennustettavaa myös hitaalla yhteydellä.

Width- ja height-attribuuttien korjaus poisti pienen asettelun siirtymän
(CLS 0,007 → 0).

## Mikä ei auttanut niin kuin odotin

LCP:n mediaani ei parantunut vaan kasvoi 0,8 sekunnista 1,1 sekuntiin.
Odotin logon keventämisen nopeuttavan LCP:tä, mutta LCP-elementti on
tekstikappale eikä logo, joten kuvan koko ei vaikuta siihen suoraan.

Todennäköinen selitys on Lighthousen simuloima Slow 4G -yhteys, jossa
samaan aikaan ladattavat tiedostot jakavat kaistan. Tämä on päätelmä,
ei varmistettu tieto, mutta luvut sopivat siihen hyvin:

- Ennen-mittauksen hitaimmassa ajossa 1,3 Mt:n logo näyttää kuuluneen
  simulaatioon. Sen lataaminen noin 1,6 Mbit/s yhteydellä kestää noin
  6,5 s, mikä vastaa eroa 0,8 s → 7,1 s. Muissa ajoissa logo ei
  ilmeisesti ehtinyt mukaan laskelmaan.
- Jälkeen-mittauksessa 28 kt:n logo on mukana joka ajossa. Sen
  siirtoaika (noin 0,15 s) ja yksi yhteyden kiertoaika (noin 0,15 s)
  vastaavat 0,3 sekunnin eroa.

Ilman kuristusta mitattu LCP-aika sen sijaan lyheni: Lighthousen
LCP breakdown -osion mukaan Element render delay laski 110 ms:sta
70 ms:iin. LCP on molemmissa mittauksissa Lighthousen hyvän rajan
(2,5 s) alapuolella.
