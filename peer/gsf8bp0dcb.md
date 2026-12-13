# Vertaiskäytettävyystesti: gsf8bp0dcb

Testattu: 12.12.2026, Lenovo-kannettava (Windows 11) ja Firefox 162.0, iPhone 18 Pro ja Safari

## 1. Ensivilkaisu

Sivusto on Antikvariaatti Vanha Sivu Ähtärissä. Se myy käytettyjä kirjoja.

## Tehtävät

2 Käytännöt: ei tehty, 1:30. Avasin ensin Tietoa meistä -sivun, josta odotin löytäväni tiedot, mutta sivulla oli vain lorem ipsumia. Siirryin Toivelomake-sivulle, jonka lopussa oli otsikko "Yhteystiedot ja aukioloajat". Otsikon alla oli tietojen sijaan teksti "Yhteystietoja ei voitu ladata. Tarkista verkkoyhteytesi ja yritä uudelleen." Ajattelin: "Verkkoyhteyteni on kyllä kunnossa." En löytänyt osoitetta, aukioloaikoja enkä yhteystapaa.

3 Valitse: ei tehty, 1:00. Kirjaluettelo-sivulla oli valinta, jolla kirjat voi järjestää nimen tai hinnan mukaan. Kirjoja ei kuitenkaan näkynyt, vaan sivulla oli pelkkä teksti "Kirjoja ei voitu ladata. Tarkista verkkoyhteytesi ja yritä uudelleen." Ajattelin: "Onpas keskeneräiset sivut." En löytänyt yhtään kirjaa, joten hinta ja saatavuus jäivät selvittämättä.

4 Kysy: tehty, 1:30. Lähetin ensin tyhjän lomakkeen. Nimesi-, Sähköposti- ja Kirjan nimi tai kirjailija -kenttien alle tuli kuhunkin kenttään sopiva virheilmoitus. Lomakkeen alle tuli lisäksi teksti "Lomakkeessa on 3 korjattavaa kohtaa. Toivetta ei ole vielä lähetetty.", mutta huomasin sen vasta, kun olin täyttänyt kentät ja painamassa Lähetä toive -painiketta uudelleen. Tekstiä ei ollut korostettu millään tavalla, esimerkiksi värillä, fonttikoolla tai laatikolla. Kun lähetin täytetyn lomakkeen, sama teksti vaihtui muotoon "Kiitos, toiveesi on valmis! Etsimme kirjaa ja otamme yhteyttä."

5 Puhelimella: ei tehty, 1:00. Valikko rivittyi kahdelle riville. Sisältö mahtui näytölle ilman sivuttaisvieritystä, ja teksti oli helppo lukea. Tiedot jäivät puhelimellakin löytymättä samoista syistä kuin tietokoneella.

## Löydökset (vakavin ensin)

### 1. Kirjat, yhteystiedot ja aukioloajat eivät lataudu (vakavuus 4, heuristiikka 9)

Tehtävissä 2, 3 ja 5 Kirjaluettelo-sivulla ja Toivelomake-sivun kohdassa "Yhteystiedot ja aukioloajat" oli sisällön sijaan virheilmoitus, joka neuvoi tarkistamaan verkkoyhteyden. Verkkoyhteyteni toimi, ja virheet näkyivät samoina myös, kun latasin sivut testin jälkeen uudelleen. Tulos oli sama tietokoneella ja puhelimella. En löytänyt yhtään kirjaa, osoitetta, aukioloaikaa tai yhteystapaa. Ajattelin ensin: "Verkkoyhteyteni on kyllä kunnossa." ja kirjaluettelon kohdalla: "Onpas keskeneräiset sivut."

Ehdotus: lataus kannattaa tarkistaa julkaistulla sivulla. Jos lataus epäonnistuu, virheilmoitus voisi kertoa, että vika on palvelussa, ja tarjota toisen tavan saada tiedot.

### 2. Sivuilla on paljon lorem ipsumia (vakavuus 3, heuristiikka 8)

Tehtävässä 2 avasin ensin Tietoa meistä -sivun, koska odotin löytäväni sieltä yhteystiedot, mutta sivulla oli vain lorem ipsumia. Heuristiikkakierroksella huomasin, että lorem ipsumia on paljon kaikilla sivuilla. Jokaisen sivun päätoiminto on silti selvä.

Ehdotus: lorem ipsumin tilalle voisi kirjoittaa lyhyen esittelyn antikvariaatista.

### 3. Yhteystiedot ja aukioloajat ovat toivelomakkeen lopussa (vakavuus 2, heuristiikka 4)

Tehtävässä 2 löysin otsikon "Yhteystiedot ja aukioloajat" vasta Toivelomake-sivun lopusta. Paikka tuntui epäloogiselta, koska odotin tietoja Tietoa meistä -sivulle.

Ehdotus: yhteystiedot ja aukioloajat voisi siirtää Tietoa meistä -sivulle tai jokaisen sivun alatunnisteeseen.

### 4. Lomakkeen virheyhteenveto ja lähetyksen vahvistus eivät erotu (vakavuus 2, heuristiikka 1)

Tehtävässä 4 kenttäkohtaiset virheet näkyivät selvästi, mutta lomakkeen alla olevaa yhteenvetoa "Lomakkeessa on 3 korjattavaa kohtaa. Toivetta ei ole vielä lähetetty." en huomannut ennen kuin painoin Lähetä toive -painiketta uudelleen. Myös onnistuneen lähetyksen viesti näkyi samassa kohdassa tavallisena tekstinä ilman korostusta.

Ehdotus: viestit voisi erottaa muusta tekstistä esimerkiksi värillä, reunuksella tai taustavärillä.

## Mikä toimi

- Valikko on samassa paikassa joka sivulla, ja nykyisen sivun nimi on lihavoitu.
- Linkit näyttävät linkeiltä, ja selaimen Takaisin-painike toimii.
- Lomake kertoo selvästi, mitä kuhunkin kenttään kirjoitetaan, ja virheilmoitukset tulevat oikean kentän alle.
- Puhelimella valikko rivittyy kahdelle riville, sisältö mahtuu näytölle ilman sivuttaisvieritystä ja teksti on helppo lukea.

## Muuta huomattua

- Ensivilkaisusta ei käynyt ilmi, kenelle sivusto on tarkoitettu.
- Kirjaluettelossa voi valita järjestyksen nimen tai hinnan mukaan, mutta en voinut kokeilla sitä, koska kirjoja ei latautunut.
