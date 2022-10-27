**x)** Lue ja tiivistä (Tässä x-alakohdassa pelkkä luku / katselu / kuuntelu riittää, ei tarvitse tehdä testejä tietokoneella. Muutama ranskalainen viiva per artikkeli riittää)

**[Karvinen 2020: Command Line Basics Revisited](https://terokarvinen.com/2020/command-line-basics-revisited/)**
- artikkeli sisältää paljon hyödyllisiä komentoja, joita voi käyttää Linuxin komentorivillä.
- komennot on avattu selityksillä ja esimerkeillä.

**[Karvinen 2018: Salt States – I Want My Computers Like This](https://terokarvinen.com/2018/salt-states-i-want-my-computers-like-this/)**
- artikkelissa on ohjeet, joilla voidaan määrittää tietokoneisiin halutut palvelut ja toiminnot Masterin ohjeistuksilla Orjille.
- sisältää linkin Salt Quickstart artikkeliin, jossa on ohjeet ja komennot Mestarin ja Orjan asennukseen.

**[Karvinen 2006: Raportin kirjoittaminen](https://terokarvinen.com/2006/raportin-kirjoittaminen-4/?fromSearch=raportin%20kirjoittaminen)**
- artikkelissa on ohjeita raportin kirjoittamista varten, kun testataan tietokoneella jotakin.
- esimerkkejä hyvistä käytänteistä ja vaatimuksista.
- esimerkkejä pahoista mokista.

**a)** Tee Saltilla tiedosto yksittäisellä komentorivillä (state.single)

Aloitin harjoituksen tekemisen omalla koneella VirtualBoxin kautta Ubuntu Serverillä (22.04.1)


Tiedoston tekeminen onnistui komennolla:

`sudo salt-call --local state.single file.managed /tmp/miikawashere`

![7501731294f00d7c15dab7772500f55e](https://user-images.githubusercontent.com/112076418/198297451-906fc720-5441-408e-a827-0e5a98cd7826.png)

Tarkistin vielä, että tiedosto oli varmasti luotu, ja että se oli oikeassa paikassa:

`ls /tmp/`

![d8077808f95ae7b66395b992e6873596](https://user-images.githubusercontent.com/112076418/198300786-f2e3aa6f-5be0-4618-abba-97bf73c1fa07.png)


**b)** Tee saltille idempotentti, infra koodina hei maailma (siis tiedostosta, /srv/salt/foo.sls)




sudo
