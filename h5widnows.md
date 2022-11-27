Lähdin seuraavien harjoitusten tekemiseen Tero Karvisen 24.11.2022 pidetyn Palvelinten hallinta -oppitunnin pohjalta. Apuna muistiinpanot ja aiemmin tunnilla tehdyt tehtävät. Harjoituksissa käytin ympäristönä omaa pöytäkonetta, jossa on Windows 10, sekä VirtualBoxin kautta Ubuntua (22.04.1 LTS).

### a) Hello Window Salt! Tee Windowsille SLS-tiedostoon Salt-tila, joka tekee tiedoston nimeltä "suolaikkuna.txt".

Tämän tyyppiinen tehtävä tulikin jo kurssin ensimmäisellä viikolla tehtyä (h1 Hello Salt), mutta ympäristönä toimi silloin Ubuntu (Linux). Lähdin tekemään tehtävää jotakuinkin samalla periaatteella kuin tein [h1_Hello Salt, b) kohdassa.](https://github.com/miljonka/Palvelinten-hallinta/blob/main/h1_Hello%20Salt.md) Tämä tehtävä oli tehty Windowsin PowerShellillä.

Aloitin luomalla "temp" kansion, jonne laitan kaikki tulostukset ja testitiedostot näistä tehtävistä. Tein kansion temp C: aseman juureen komennolla: `mkdir temp`

```powershell
PS C:\>
PS C:\> mkdir temp
PS C:\> cd temp
PS C:\temp> ls
PS C:\temp>

```
Nyt minulla oli tyhjä testikansio valmiina tehtävää varten, joten siirryin itse tehtävään.

Aloitin tekemällä C:/ polkuun srv/salt/saltwindow kansiot. Tein kansiot samalla tavalla kuin tekisin Ubuntulla selkeyden vuoksi. Eli "saltwindow" on tila, joka luo tiedoston nimeltä "suolaikkuna.txt". Tämän jälkeen menin "saltwindow" kansioon ja loin sinne init.sls tiedoston käyttämällä notepadia tekstieditorina komennolla: `notepad.exe init.sls`.  init.sls tiedoston sisällöksi tuli polku mihin tiedosto luodaan ja luotavan tiedoston nimi ja contents osioon tiedoston sisältö.

![notepad](https://user-images.githubusercontent.com/112076418/204102211-9ddeea80-1a0a-4f88-82cd-bdf72057d233.png)

```powershell
PS C:\temp> cd C:/
PS C:\> mkdir /srv/salt/saltwindow
PS C:\> cd /srv/salt/saltwindow
PS C:\srv\salt\saltwindow>
PS C:\srv\salt\saltwindow> notepad.exe init.sls
PS C:\srv\salt\saltwindow> cat .\init.sls
c:/temp/suolaikkuna.txt:
  file.managed:
    - contents: "suolaa"
PS C:\srv\salt\saltwindow>
```

Seuraavaksi kokeilin ajaa tilaa. Oppitunnilla tuli ilmi, että Windowsilla täytyy jostain syystä syöttää komennolle tilan polku, ja tila täytyy ajaa /srv/salt kansiosta. Menin siis kansioon C:/srv/salt ja ajoin tilan komennolla: ` salt-call --file-root=C:/srv/salt --local state.apply saltwindow`. Komento `salt-call --file-root=. --local state.apply saltwindow` ajaa saman asian. Piste kuvastaa nykyistä hakemistoa.

```powershell
PS C:\srv\salt\saltwindow> cd ..
PS C:\srv\salt>
PS C:\srv\salt> salt-call --file-root=C:/srv/salt --local state.apply saltwindow
local:
----------
          ID: c:/temp/suolaikkuna.txt
    Function: file.managed
      Result: True
     Comment: File c:/temp/suolaikkuna.txt updated
     Started: 19:35:17.019452
    Duration: 52.703 ms
     Changes:
              ----------
              diff:
                  New file

Summary for local
------------
Succeeded: 1 (changed=1)
Failed:    0
------------
Total states run:     1
Total run time:  52.703 ms
PS C:\srv\salt>
```
Tilan ajaminen onnistui, joten tarkistin vielä, että näin oli tapahtunut katsomalla temp kansion sisälle.

![suolaikkuna](https://user-images.githubusercontent.com/112076418/204102070-e73f6f0c-465b-4c73-99c5-fba122d63d9b.png)

Haluttu tila saavutettu!

### b) Ei vihkoa, ei kynää. Kerää Windows-koneen tekniset tiedot tekstitiedostoon. Vapaaehtoinen bonus: Saatko tiedot tallennettua myös json-muodossa?

Aloitin menemällä C:/temp kansioon, jonne halusin tallentaa Windows-koneen tiedot. 

Koneen tiedot Windowsilla onnistui samalla komennolla kuin [h1 Hello Salt d)](https://github.com/miljonka/Palvelinten-hallinta/blob/main/h1_Hello%20Salt.md) kohdassa, eli `salt-call --local grains.items`.

 Koneen tiedot tekstitiedostoksi onnistui yksinkertaisesti osoittamalla komennolle, että minkä nimiseen tiedostoon tiedot tallennetaan: `salt-call --local grains.items > koneentiedot.txt`

![123](https://user-images.githubusercontent.com/112076418/204110257-89896814-bb61-4d81-a18e-c0604a3141eb.png)

Tiedot sain tallennettua JSON muotoon [SaltStackin Display return data in JSON format](https://docs.saltproject.io/en/latest/ref/output/all/salt.output.json_out.html) -ohjeen avulla.

 Komennolla `salt-call --local grains.items --out=json > koneentiedot.json` tiedot muuttuivat json muotoon.

![jsonn](https://user-images.githubusercontent.com/112076418/204110217-7b55dc38-bcdf-4c23-8c30-dff983926634.png)

Nyt minulla oli molemmissa muodoissa tallennetut tiedot.

c) Kop kop. Onko TCP-portti auki vai kiinni? Näytä esimerkit portin kokeilusta Linuxilla ja Windowsilla. Näytä kummallakin käyttöjärjestelmällä ainakin yksi avoin ja yksi suljettu portti. (Kokeile tätä vain omaan koneeseesi. Vieraiden koneiden ja verkkojen porttiskannaaminen on kiellettyä. Yksittäisen portin testaavat komennot ovat suositeltavia, esim. nc, tnc)












