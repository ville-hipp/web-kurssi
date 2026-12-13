# Vertaiskäytettävyystesti: tuzhpldwc3

Testattu: 13.12.2026, Lenovo-kannettava (Windows 11) ja Firefox 162.0, iPhone 18 Pro ja Safari

## 1. Ensivilkaisu

Sivusto on "Kone Kallio Oy" Kurikassa. Kone-Kallio vuokraa rakennus- ja pihakoneita Kurikassa.

## Tehtävät

2 Käytännöt: tehty, 0:20. Yrityksen tarkka osoite ja aukioloajat näkyivät jokaisen sivun alareunassa. Yhteyttä voi ottaa Ota yhteyttä -sivun yhteydenottolomakkeella.

3 Valitse: tehty, 1:40. Tuotesivulla koneita voi rajata valitsemalla suodattimeksi "Kaikki" tai yksittäisen kategorian, kuten "Lift" tai "Excavator". Valinnalla "Vain vapaat" saa näkyviin vain vapaat koneet, ja koneita voi etsiä myös hakusanalla. Epäröin kategorian valinnassa, koska vaihtoehto "Kaikki" oli suomeksi kuten muukin sivusto, mutta muut kategoriat olivat englanniksi. Valitsin saksimallisen henkilönostimen "Scissor lift 8 m", jonka tiedoissa näkyivät selvästi "125€/Päivä" ja "Vapaa".

4 Kysy: tehty, 1:25. Lomakkeessa oli kentät Nimi, Sähköposti, Puhelinnumero (vapaaehtoinen) ja Viesti. Täytin nimen ja viestin ja kirjoitin sähköpostiosoitteen ilman @-merkkiä. Kun yritin lähettää lomakkeen, tuli virheilmoitus "Please enter an email address." Korjasin osoitteen, sain lomakkeen lähetettyä, ja näkyviin tuli selkeä ponnahdusilmoitus "Viesti lähetetty."

5 Puhelimella: tehty, 0:20. Valikko oli oikeassa yläkulmassa kolmen vaakaviivan painikkeena, josta aukesi pudotusvalikko sivujen nimineen. Sisältö mahtui näytölle ilman sivuttaisvieritystä, ja kaikki tiedot löytyivät yhtä selvästi kuin tietokoneella.

## Löydökset (vakavin ensin)

### 1. Osa sivustosta on englanniksi (vakavuus 3, heuristiikka 2)

Muuten suomenkielisellä sivustolla koneiden kategoriat, kuten "Lift" ja "Excavator", koneiden nimet, kuten "Scissor lift 8 m", ja lomakkeen virheilmoitukset ovat englanniksi. Tehtävässä 3 epäröin kategorian valinnassa, koska vaihtoehto "Kaikki" oli suomeksi mutta muut kategoriat englanniksi. Tehtävässä 4 virheellisestä sähköpostiosoitteesta tuli ilmoitus "Please enter an email address.", ja kun lähetin tyhjän lomakkeen, Nimi-kentän alle tuli "Please fill out this field." Selaimeni ja käyttöjärjestelmäni ovat suomenkielisiä.

Ehdotus: kategoriat, koneiden nimet ja virheilmoitukset voisi kirjoittaa suomeksi, esimerkiksi "Henkilönostimet", "Kaivinkoneet" ja "Kirjoita sähköpostiosoite muodossa nimi@esimerkki.fi".

### 2. Etusivu ei kerro, kenelle koneita vuokrataan (vakavuus 2, heuristiikka 10)

Ensivilkaisulla selvisi, mitä yritys vuokraa ja missä, mutta ei se, kenelle. Heuristiikkakierroksella huomasin, että etusivun ainoa varsinainen sisältö on lause "Kone-Kallio vuokraa rakennus- ja pihakoneita Kurikassa", eikä etusivu kerro, kenelle koneita vuokrataan.

Ehdotus: etusivulle voisi lisätä lyhyen esittelyn siitä, vuokrataanko koneita yksityisille, yrityksille vai molemmille ja miten vuokraus toimii.

### 3. Tuotesivu ei kerro, montako konetta näytetään (vakavuus 2, heuristiikka 1)

Tuotesivu ei kerro missään vaiheessa, montako konetta listassa näytetään. Kun haku ei löydä mitään, sivulle tulee pelkkä teksti "Lista on Tyhjä".

Ehdotus: listan yläpuolella voisi olla tilarivi, esimerkiksi "Näytetään 4 konetta". Tyhjän haun viesti voisi kertoa esimerkiksi "Hakusanalla ei löytynyt koneita."

### 4. Yrityksen nimi kirjoitetaan eri tavoin (vakavuus 1, heuristiikka 4)

Etusivulla yrityksen nimi on "Kone-Kallio", mutta muualla teksteissä ja logossa "Kone Kallio Oy".

Ehdotus: nimen voisi kirjoittaa kaikkialla samalla tavalla.

## Mikä toimi

- Osoite ja aukioloajat näkyvät jokaisen sivun alareunassa. Löysin ne 20 sekunnissa sekä tietokoneella että puhelimella.
- Valikko toimii hyvin. Puhelimella kolmen viivan painikkeesta aukeaa pudotusvalikko.
- Koneiden haku ja suodatus toimivat, ja hinta ja saatavuus näkyvät selvästi, esimerkiksi "125€/Päivä" ja "Vapaa".
- Lomakkeen virheilmoitukset tulevat suoraan oikean kentän alle, ja lähetyksestä tulee selkeä ilmoitus, jonka voi sulkea Ok-painikkeella tai Esc-näppäimellä.
- Sivuilla ei ole lorem ipsumia.

## Muuta huomattua

- Ei muita havaintoja.
