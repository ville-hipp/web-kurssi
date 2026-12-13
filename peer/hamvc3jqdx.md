# Vertaiskäytettävyystesti: hamvc3jqdx

Testattu: 13.12.2026, Lenovo-kannettava (Windows 11) ja Firefox 162.0, iPhone 18 Pro ja Safari

## 1. Ensivilkaisu

Yritys on Mäkelän tilapuoti Ilmajoella. Ensivilkaisulla jää epäselväksi, että mitä yritys myy ja kenelle

## Tehtävät

2 Käytännöt: tehty, 1:00. Avasin Yhteystiedot-sivun. Sivulla oli painike "Katso aukioloajat", josta sain näkyviin aukioloajat ja yrityksen tarkan osoitteen. Samalla sivulla oli myös lomake, jolla yritykseen saa yhteyden.

3 Valitse: tehty, 1:00. Sivulla ei ollut hakua, joten etsin tuotteen selaamalla valikoimaa. Tuotteet voi rajata painikkeilla "Kaikki tuotteet" ja "Sesongissa nyt". Valitsin porkkanat, joiden kohdalla näkyi hinta 2,40/kg ja merkintä "Sesongissa nyt". Porkkanoiden saatavuudesta ei kerrottu mitään, vaikka toisen tuotteen kohdalla luki "Vähissä".

4 Kysy: tehty, 1:15. Täytin nimen, jätin sähköpostiosoitteen tyhjäksi ja kirjoitin viestiksi "Moi". Kun yritin lähettää lomakkeen, sähköpostikentän alle tuli virheilmoitus "Syötä sähköpostiosoitteesi" ja viestikentän alle "Kirjoita vähintään 10 merkkiä." Ilmoitukset olivat selkeitä. Korjasin kentät ja sain lomakkeen lähetettyä, ja lähetyksestä tuli selkeä vahvistus.

5 Puhelimella: tehty, 0:30. Valikko mahtui yhdelle riville, ja sisältö mahtui näytölle ilman sivuttaisvieritystä. "Katso aukioloajat" -painike toimi puhelimella samoin kuin tietokoneella, ja löysin tiedot samasta paikasta.

## Löydökset (vakavin ensin)

### 1. Etusivulla on lorem ipsumia, joten tuotteet ja kohderyhmä jäävät epäselviksi (vakavuus 3, heuristiikka 8)

Ensivilkaisulla selvisivät yrityksen nimi ja sijainti, mutta jäi epäselväksi, mitä tilapuoti myy ja kenelle. Heuristiikkakierroksella huomasin, että etusivulla ja tilapuodin historiasta kertovilla sivuilla on lorem ipsumia, minkä vuoksi kohderyhmä jää epäselväksi.

Ehdotus: etusivulla voisi kertoa lyhyesti, mitä tilapuoti myy ja kenelle, ja lorem ipsumin tilalle voisi kirjoittaa oikean tekstin tilan historiasta.

### 2. Saatavuutta ei kerrota johdonmukaisesti (vakavuus 2, heuristiikka 1)

Tehtävässä 3 valitsin porkkanat. Niiden kohdalla näkyi hinta ja merkintä "Sesongissa nyt", mutta saatavuudesta ei kerrottu mitään, vaikka toisen tuotteen kohdalla luki "Vähissä". Asiakkaan on vaikea päätellä, paljonko tuotetta on jäljellä.

Ehdotus: jokaisessa tuotteessa voisi näkyä saatavuus, esimerkiksi "Saatavilla", "Vähissä" tai "Loppu".

### 3. Tilarivi kertoo aluksi väärän tuotemäärän (vakavuus 2, heuristiikka 1)

Tuotesivulla luki aluksi "Näytetään 8 / 8 tuotetta. Lisää tuotteita saat painikkeesta "Näytä lisää"." Kun painoin Näytä lisää -painiketta, teksti muuttui muotoon "Näytetään 12 / 12 tuotetta." Sivulta ei siis näe heti, että tuotteita on yhteensä 12.

Ehdotus: tilarivi voisi kertoa kokonaismäärän alusta asti, esimerkiksi "Näytetään 8 / 12 tuotetta".

### 4. Alatunnisteen Yhteystiedot-otsikon alla ei ole yhteystietoja (vakavuus 2, heuristiikka 4)

Jokaisen sivun alareunassa on otsikko "Yhteystiedot", mutta sen alla ei ole millään sivulla yhteystietoja. Tehtävässä 2 löysin yhteystiedot Yhteystiedot-sivulta.

Ehdotus: alatunnisteeseen voisi lisätä osoitteen ja yhteystiedot tai poistaa otsikon.

### 5. Viestin vähimmäispituus selviää vasta virheilmoituksesta (vakavuus 2, heuristiikka 5)

Tehtävässä 4 kirjoitin viestiksi "Moi", ja viestikentän alle tuli virheilmoitus "Kirjoita vähintään 10 merkkiä." Lomake ei kerro vähimmäispituutta etukäteen.

Ehdotus: vähimmäispituuden voisi kertoa kentän ohjetekstissä.

### 6. Aukioloajat ovat painikkeen takana (vakavuus 1, heuristiikka 10)

Tehtävässä 2 aukioloajat ja osoite tulivat näkyviin vasta, kun painoin "Katso aukioloajat" -painiketta. Löysin ne nopeasti, mutta ne voisivat näkyä ilman erillistä painallusta.

Ehdotus: aukioloajat ja osoite voisivat näkyä Yhteystiedot-sivulla suoraan.

## Mikä toimi

- Yhteystiedot-sivulta löytyivät osoite, aukioloajat ja yhteydenottolomake minuutissa.
- Tuotteiden hinnat näkyivät selvästi, esimerkiksi 2,40/kg, ja tuotteita voi rajata painikkeilla "Kaikki tuotteet" ja "Sesongissa nyt".
- Lomakkeen virheilmoitukset olivat selkeitä ja tulivat oikean kentän alle, ja lähetyksestä tuli selkeä vahvistus.
- Puhelimella valikko mahtui yhdelle riville, sisältö mahtui näytölle ilman sivuttaisvieritystä ja "Katso aukioloajat" -painike toimi.

## Muuta huomattua

- Sivulla ei ole hakua. Löysin tuotteen silti minuutissa selaamalla ja käyttämällä rajauspainikkeita.
