# Luovutusraportti: Antikvariaatti Vanha Sivu

**Vastaanottaja:** Erkki Lahti, Antikvariaatti Vanha Sivu  
**Sivusto:** https://ville-hipp.github.io/web-kurssi/  
**Lähdekoodi:** https://github.com/ville-hipp/web-kurssi  
**Päivämäärä:** 18.12.2026

Hei Erkki,

tämä raportti kertoo sivuston lopullisen tilanteen: mitä tehtiin, miten lopputulos poikkeaa alkuperäisestä suunnitelmasta, miten käyttäjätestauksen palaute käsiteltiin ja mitä on vielä jäljellä.

## Mitä tehtiin

Sivustossa on neljä sivua, joilla on yhteinen ylätunniste, navigaatio ja alatunniste.

| Sivu | Sisältö |
| --- | --- |
| **Etusivu** | Lyhyt esittely, linkki kirjavalikoimaan ja kolme tuoreinta uutistanne. |
| **Tietoja meistä** | Esittely antikvariaatista ja myymälän tiedot: yhteyshenkilö, osoite ja aukioloajat. |
| **Kirjavalikoima** | Haku kirjan nimellä tai kirjailijalla, kirjan kunto sanallisesti ja hinta euroina. Kirjat ladataan 20 kerrallaan Näytä lisää -painikkeella, ja ne voi järjestää hinnan mukaan. Jos hakusanalla ei löydy kirjoja, sivu ohjaa jättämään kirjatoiveen. |
| **Kirjatoive** | Lomake, joka tarkistaa sähköpostiosoitteen ja vaatii vähintään kirjan nimen tai kirjailijan. Hyväksytyn toiveen jälkeen näytetään yhteenveto ja kerrotaan, ettei toivetta ole vielä lähetetty. Kirjan nimi ja kirjailija säilyvät selaimessa, jos sivu suljetaan kesken täytön. |

Kirjat, uutiset, myymälän tiedot ja kuntoluokkien sanat tulevat suoraan järjestelmästänne, joten sivusto näyttää aina ajantasaiset tiedot.

Sivusto toimii puhelimella ja tietokoneella sekä pelkällä näppäimistöllä. Se noudattaa käyttäjän valitsemaa vaaleaa tai tummaa teemaa. Jos järjestelmästänne ei saada tietoja, sivu kertoo sen ja tarjoaa mahdollisuuden yrittää uudelleen. Silloin näkyvät myös myymälän osoite ja aukioloajat, jotta asiakas voi tulla paikan päälle.

## Toteutetut muutospyynnöt

### Lajittelu hinnan mukaan ja kunto sanoina

Toivoitte, että kirjat voi lajitella hinnan mukaan ja että kunto näytetään sanoina numeron sijaan.

- **Kunto sanoina** ([commit 941c2c2](https://github.com/ville-hipp/web-kurssi/commit/941c2c243948f0ca339cea79e429fd63359671a2)): Kirjavalikoima hakee kuntoluokkien sanat asiakastiedoistanne, esimerkiksi "hyvä" tai "kuin uusi". Aiemmin sanat oli kirjoitettu sivuston koodiin. Nyt voitte muuttaa niitä omassa järjestelmässänne, eikä sivustoon tarvitse tehdä muutoksia. Jos asiakastietoja ei poikkeuksellisesti saada, kirjat näytetään silti ja kunto näkyy numerona asteikolla 1–5, esimerkiksi "4/5".
- **Lajittelu hinnan mukaan** ([commit d68d21f](https://github.com/ville-hipp/web-kurssi/commit/d68d21f842c143dc32381964222fc6c20f10ecfa)): Hakukentän alla on Järjestä-valinta, jossa vaihtoehdot ovat "Nimen mukaan (A–Ö)" ja "Hinnan mukaan, halvin ensin". Lista päivittyy heti, kun valinta vaihtuu. Hakusana säilyy, ja järjestys pysyy samana myös Näytä lisää -painikkeella ladatuissa kirjoissa.

Järjestelmänne lajittelee kirjat vain halvimmasta alkaen, joten kalleimmasta alkavaa järjestystä ei ole. Nimen mukainen järjestys on järjestelmänne oletus, joten se on myös valinnan oletus.

### Uutiset etusivulle

Toivoitte 9.12.2026, että etusivulla näytetään kolme tuoreinta uutistanne. Jokaisessa uutisessa näkyy päivämäärä muodossa 7.12.2026 sekä otsikko ja teksti täsmälleen sellaisina kuin ne on kirjoitettu. Kävijä voi merkitä uutisen luetuksi, jolloin se himmenee, ja merkintä säilyy, kun hän palaa sivulle myöhemmin. Uusi uutinen näkyy lukemattomana. Jos uutispalvelu ei vastaa, uutisosio jää piiloon ja muu etusivu toimii normaalisti.

## Poikkeamat alkuperäisestä suunnitelmasta

| Suunnitelma (5.11.2026) | Lopputulos | Syy |
| --- | --- | --- |
| Navigaatiossa kolme linkkiä: Kirjaluettelo, Jätä kirjatoive ja Yhteystiedot. | Navigaatiossa on kaikki neljä sivua: Etusivu, Tietoja meistä, Kirjatoive ja Kirjavalikoima. | Jokaiselle sivulle pääsee mistä tahansa sivulta, myös takaisin etusivulle. |
| Tietoja-sivulla kuva liikkeestä, puhelinnumero ja sähköpostiosoite. | Sivulla on yhteyshenkilö, osoite ja aukioloajat. | Kuvaa, puhelinnumeroa ja sähköpostiosoitetta ei saatu. Ne voidaan lisätä myöhemmin (ks. Mitä on vielä jäljellä). |
| Esimerkkiaineisto, joka vaihdetaan myöhemmin oikeisiin tietoihin. | Kirjat, uutiset, myymälän tiedot ja kuntoluokkien sanat tulevat järjestelmästänne. | Tiedot olivat saatavilla järjestelmästänne, joten esimerkkiaineistoa ei tarvittu. |
| Aluksi yksi hakukenttä, ei muita hakuvalintoja. | Haun lisäksi kirjat voi järjestää hinnan mukaan. | Muutospyyntönne. |
| Etusivulla lyhyt tervetuloteksti. | Etusivulla on myös kolme tuoreinta uutista. | Muutospyyntönne 9.12.2026. |
| Ei mainintaa teemasta. | Sivusto noudattaa käyttäjän valitsemaa vaaleaa tai tummaa teemaa. | Tummalla teemalla lukeminen on helpompaa niille, jotka käyttävät sitä koko laitteessaan. Värit pysyvät Metsä-paletin mukaisina. |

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

## Mitä on vielä jäljellä

| Asia | Mitä tarvitaan | Keneltä |
| --- | --- | --- |
| Kirjatoiveen lähetys sähköpostiinne | Lomake tarkistaa toiveen, mutta ei vielä lähetä sitä. Lähetettävät tiedot ovat sähköpostiosoite, kirjan nimi, kirjailija ja lisätiedot. Kun lähetys otetaan käyttöön, painikkeen teksti "Tarkista toive" ja yhteenvedon viesti muutetaan vastaamaan todellista lähetystä. | IT-kumppaninne |
| Tietosuojateksti | Kuvaus siitä, miten toiveiden yhteystietoja käsitellään. Teksti on lisättävä lomakkeen yhteyteen ennen lähetyksen käyttöönottoa. | Te ja IT-kumppaninne |
| Kuva myymälästä | Kuva ja lupa sen käyttöön. Kuva lisätään Tietoja meistä -sivulle. | Te |
| Puhelinnumero ja sähköpostiosoite | Yhteystiedot Tietoja meistä -sivulle, jos haluatte asiakkaiden ottavan yhteyttä myös niiden kautta. | Te |
| Kirjaluettelon tietojen tarkistus | Luettelossa on viisi kirjaa neljältä eri kirjailijalta, ja niiden kaikkien nimi on englanninkielinen "A Northern Lake". Ne näkyvät nimen mukaisessa järjestyksessä listan alussa. Tarkistakaa, ovatko nimet oikein, ja korjatkaa ne tarvittaessa omassa järjestelmässänne. Sivustoon ei tarvita muutoksia. | Te |
| Lajittelu kalleimmasta alkaen (valinnainen) | Voidaan lisätä valinnaksi, jos järjestelmänne alkaa tukea sitä. | IT-kumppaninne, sitten sivuston ylläpitäjä |
| Kansikuvat (valinnainen) | Kirjojen kuvat ja niiden liittäminen luetteloon. Sen jälkeen kuvat voidaan näyttää kirjavalikoimassa. | Te ja IT-kumppaninne |

Ystävällisin terveisin,  
Ville Hippeläinen
