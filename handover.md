# Luovutusraportti: Antikvariaatti Vanha Sivu

**Vastaanottaja:** Erkki Lahti, Antikvariaatti Vanha Sivu  
**Sivusto:** https://ville-hipp.github.io/web-kurssi/  
**Lähdekoodi:** https://github.com/ville-hipp/web-kurssi  
**Päivämäärä:** 18.12.2026

Hei Erkki,

tämä raportti kertoo, miten käyttäjätestauksen palaute on käsitelty: mitä korjattiin ja mitä jätettiin tekemättä perusteluineen.

## Käyttäjätestauksen palaute

Sivuston testasi yksi ulkopuolinen testaaja 13.12.2026. Testattavana oli 26.11.2026 valmistunut versio (tagi `e4`), joten testi ei kattanut sen jälkeen tehtyjä muutoksia. Testaaja käytti Chromea työpöydällä ja puhelinnäkymässä (375 px). Testaaja kävi läpi info-sivut, haki kirjoja kirjavalikoimasta, täytti kirjatoivelomakkeen, käytti sivustoa pelkällä näppäimistöllä ja tarkisti puhelinnäkymän.

### Mikä toimi

Testaajan mukaan seuraavat asiat toimivat, joten niihin ei tehty muutoksia:

- Värit ovat hyvät ja teksti on helppo lukea.
- Info-sivuilta näkee heti, missä kauppa sijaitsee.
- Sivustoa voi käyttää pelkällä näppäimistöllä.
- Kirjahaku löytää kirjat.
- Sivut toimivat puhelimella.
- Kirjatoivelomake huomaa virheellisen sähköpostiosoitteen ja tilanteen, jossa sekä kirjan nimi että kirjailija puuttuvat.
- Uusi yhteenveto korvaa vanhan, kun toiveen tarkistaa uudelleen.
- Yhteenveto kertoo rehellisesti, ettei toivetta ole vielä lähetetty sähköpostilla.

### Löydökset ja niiden käsittely

| # | Löydös tai ehdotus | Ratkaisu |
| --- | --- | --- |
| 1 | Lisätiedot-kentän otsikko on työpöydällä eri kohdassa kuin muiden kenttien otsikot | Korjattu 2.12.2026 ([6eed448](https://github.com/ville-hipp/web-kurssi/commit/6eed448623029bf659039a3bc6a0f0d78ed94042)) |
| 2 | Modernimpi ulkoasu sekä kuvat kaupasta ja kirjojen kansista | Ei toteutettu tässä vaiheessa; kaupan kuva jää jäljellä olevaksi työksi |

#### 1. Lisätiedot-kentän otsikon sijainti työpöydällä

**Testaajan havainto:** Kirjatoivesivulla työpöytänäkymässä otsikko "Lisätiedot (vapaaehtoinen)" näkyi tekstikentän alareunan tasalla vasemmalla, kun muiden kenttien otsikot olivat kentän vieressä. Puhelimella sama kohta näkyi oikein.

**Syy:** Testatussa versiossa lomakkeelle ei ollut omaa asettelua, joten selain asetteli kentät oletustavallaan. Tavallisten tekstikenttien otsikot asettuivat silloin kentän viereen, mutta Lisätiedot-otsikko asettui monirivisen tekstikentän alareunan tasalle. Kapealla puhelinnäytöllä kenttä ei mahtunut otsikon viereen, minkä vuoksi vika näkyi vain työpöydällä.

**Korjaus:** Kirjatoivelomakkeen asettelu tehtiin uudelleen 2.12.2026, ennen testipäivää, mutta testi tehtiin vanhemmalle versiolle. Nyt lomake on yksipalstainen, ja jokaisen kentän otsikko on kentän yläpuolella samassa vasemmassa reunassa. Muutos: [commit 6eed448](https://github.com/ville-hipp/web-kurssi/commit/6eed448623029bf659039a3bc6a0f0d78ed94042).

**Tarkistus:** Tarkistin nykyisen version Chromessa 1280 ja 1920 pikselin levyisessä ikkunassa. Molemmilla leveyksillä kaikki otsikot, myös Lisätiedot-otsikko, ovat kentän yläpuolella samassa vasemmassa reunassa. Asettelu on sama kaikilla näytön leveyksillä, joten se näyttää samalta myös puhelimella.

#### 2. Modernimpi ulkoasu ja kuvat

**Testaajan ehdotus:** Sivut ovat yksinkertaiset. Testaajan mielestä tämä ei sinänsä haittaa, mutta ulkoasu voisi olla modernimpi. Kuva kaupasta auttaisi tunnistamaan paikan, ja kirjavalikoimaan voisi lisätä kansikuvia.

**Päätös ja perustelut:**

- **Ulkoasu:** Yksinkertainen ulkoasu on tietoinen valinta. Toimeksiannossa toivoitte tummanvihreää ja kermanvalkoista sivustoa, joka tuntuu vanhalta paperilta, ja testaaja kehui värejä ja luettavuutta. Ulkoasun uudistaminen olisi isompi muutos, josta pitäisi sopia kanssanne erikseen.
- **Kansikuvat:** Kirjaluettelon tiedoissa ei ole kansikuvia. Niiden lisääminen edellyttäisi, että kirjat kuvataan ja kuvat liitetään luetteloon.
- **Kuva kaupasta:** Ehdotus on hyvä, ja kuva kaupasta oli mukana jo alkuperäisessä suunnitelmassa. Käytössäni ei kuitenkaan ole kuvaa myymälästänne. Kuvapankin kuvaa en halua käyttää, koska se ei auttaisi tunnistamaan oikeaa paikkaa. Kuva lisätään Tietoja meistä -sivulle, kun toimitatte sen ja annatte luvan sen käyttöön.
