# Antikvariaatti Vanha Sivu

Web-ohjelmoinnin perusteet -kurssin projektityö: verkkosivusto kuvitteelliselle Ähtäriläiselle antikvariaatille (toimeksianto 33, asiakas Nº 10).

- **Sivusto:** https://ville-hipp.github.io/web-kurssi/
- **Luovutusraportti asiakkaalle:** [handover.md](handover.md). Raportissa kerrotaan, mitä tehtiin, miten lopputulos poikkeaa suunnitelmasta, miten käyttäjätestauksen palaute käsiteltiin ja mitä on vielä jäljellä.

## Asiakkaan muutospyyntö

Muutospyyntö: lajittelu hinnan mukaan ja kunto sanoina numeron sijaan.

| Muutos | Missä | Commit |
| --- | --- | --- |
| Kuntoluokkien sanat haetaan asiakastiedoista (`/customer`, kenttä `conditions`) | `app.js`: `alustaKirjavalikoima()`, funktiot `haeKuntosanat()`, `kuntosanat()` ja `kuntoTekstina()` | [941c2c2](https://github.com/ville-hipp/web-kurssi/commit/941c2c243948f0ca339cea79e429fd63359671a2) |
| Lajittelu hinnan mukaan (`sort=price`) | `listing.html`: valinta `#jarjestys`; `app.js`: `alustaKirjavalikoima()`; `style.css`: `#jarjestysvalinta` | [d68d21f](https://github.com/ville-hipp/web-kurssi/commit/d68d21f842c143dc32381964222fc6c20f10ecfa) |

## Tiedostot

| Tiedosto | Sisältö |
| --- | --- |
| `index.html`, `about.html`, `listing.html`, `contact.html`, `404.html` | Sivuston sivut |
| `app.js` | Kaikkien sivujen JavaScript |
| `style.css` | Kaikkien sivujen tyylit |
| `plan.md` | Alkuperäinen ehdotus asiakkaalle |
| `moodboard.md` | Ulkoasun tunnelmataulu |
| `performance.md` | Suorituskykymittaukset (E5) |
| `a11y.md` | Saavutettavuustarkistus |
| `peer/` | Vertaistestiraportit muiden sivustoista (E6) |
| `handover.md` | Luovutusraportti asiakkaalle |
| `ai-log.md` | Tekoälyn käytön loki |

## Tagit

`e1`–`e6` ovat viikkotehtävien palautukset, `live` on live-tehtävä ja `final` on lopputyö.
