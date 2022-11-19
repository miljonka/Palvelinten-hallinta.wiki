Lähdin seuraavien harjoitusten tekemiseen Tero Karvisen 17.11.2022 pidetyn Palvelinten hallinta -oppitunnin pohjalta. Apuna muistiinpanot ja aiemmin tunnilla tehdyt tehtävät. Harjoituksissa käytin VirtualBoxin kautta Ubuntu Desktoppia(22.04.1 LTS) ja Ubuntu Serveriä(22.04.1 LTS). Tehtävissä Ubuntu Server toimi Masterina ja Ubuntu Desktop Orjana.

### a) Hei komento! Tee järjestelmään uusi "hei maailma" -komento ja asenna se orjille Saltilla. Liitä raporttiisi orjan 'ls -l /usr/local/bin/' tulosteesta ainakin se rivi, jolla näkyy uuden komentotiedostosi oikeudet. 

Lähdin tekemään tehtävää sillä ajatuksella, että luon ensin komennon, joka tulostaa tekstin "hei maailma" ja testaan paikallisesti, että se toimii ja sen jälkeen niin, että komennon voi syöttää mistä tahansa polusta. 

Aloitin luomalla kotihakemistooni kansion, jonne tulevaisuudessa laitan kaikki tekemäni komennot. Lisäsin kansioon uuden hei.sh tiedoston ja sinne sisällön.
```bash
miika@UbuntuServer:~$ mkdir komennot
miika@UbuntuServer:~$ cd komennot
miika@UbuntuServer:~/komennot$ nano hei.sh
miika@UbuntuServer:~/komennot$ cat hei.sh
#!/usr/bin/bash
echo "Hei maailma"
```
Nopea testi toimiiko komento:
```bash
miika@UbuntuServer:~/komennot$ ./hei.sh
hei.sh: command not found
```

Tiedoston luomisen jälkeen oli tiedostosta tehtävä ajettava tiedosto. Ajettavaa tiedostoa kuvaa kirjain "x". Komennolla `ls -l hei.sh` näin, että kukaan ryhmä ei pysty ajamaan tiedostoa. 

```bash
miika@UbuntuServer:~/komennot$ ls -l hei.sh
-rw-rw-r-- 1 miika miika 35 Nov 19 15:17 hei.sh
```
Tein tiedostosta ajettavan jokaiselle ryhmälle komennolla: `chmod ugo+x hei.sh` (ugo = user/group/others).
Tarkistin perään vielä, että muutos tuli voimaan taas `ls -l hei.sh` komennolla:
```bash
miika@UbuntuServer:~/komennot$ chmod ugo+x hei.sh
miika@UbuntuServer:~/komennot$ ls -l hei.sh
-rwxrwxr-x 1 miika miika 35 Nov 19 15:17 hei.sh
```
Nyt tiedosto oli kaikinpuolin kunnossa, joten testasin ajaa sen paikallisesti komennolla: `./hei.sh`
```bash
miika@UbuntuServer:~/komennot$ ./hei.sh
Hei maailma
```

Tiedoston ajaminen "komennot" -kansion ulkopuolella:

```bash
miika@UbuntuServer:~$ ./hei.sh
-bash: ./hei.sh: No such file or directory
miika@UbuntuServer:~$ ./komennot/hei.sh
Hei maailma
miika@UbuntuServer:~$ 
```


Jos tiedostoa halutaan pystyä ajamaan mistä vain kansiosta tai polusta ilman, että joka kerta syötetään sen suhteellinen polku, on se lisättävä käyttäjän `/usr/local/bin` kansioon. Kopioin tekemäni hei.sh -tiedoston kyseiseen polkuun komennolla: `sudo cp hei.sh /usr/local/bin`. Tähän komentoon piti käyttää `sudo` sillä se vaikuttaa kaikkiin käyttäjiin. Tarkistin vielä, että tiedosto on paikallaan menemällä kansioon ja syöttämällä `ls -l`

```bash
miika@UbuntuServer:~/komennot$ sudo cp hei.sh /usr/local/bin
miika@UbuntuServer:~/komennot$ cd /usr/local/bin
miika@UbuntuServer:/usr/local/bin$ ls -l
-rwxr-xr-x 1 root root 35 Nov 19 16:01 hei.sh
```
Nyt komentoa pystyi ajamaan mistä vain yksinkertaisesti syöttämällä komentoriville tiedoston nimen. Kokeilin komentoa kotihakemistossani, sekä /tmp kansion sisällä:
```bash
miika@UbuntuServer:~$ hei.sh
Hei maailma
miika@UbuntuServer:~$ cd /tmp
miika@UbuntuServer:/tmp$ hei.sh
Hei maailma
``` 
Nyt kun komento toimi käsinasennettuna mistä vain kansiosta UbuntuServerillä, oli aika automatisoida asennus Saltilla ja testata toimiiko komento Orjalla. (Ubuntu Desktop on orja tässä tapauksessa)

Kopioin suoraan aikasemmin tehdyn "komennot" -kansion ja sen sisällön (hei.sh komento) kotihakemistostani `/srv/salt` polkuun komennolla: <br> `sudo cp -r komennot/ /srv/salt/`

```bash
miika@UbuntuServer:~$ sudo cp -r komennot/ /srv/salt/
miika@UbuntuServer:~$ cd /srv/salt
miika@UbuntuServer:/srv/salt$ ls
apache  komennot  ssh  vieras
miika@UbuntuServer:/srv/salt$ cd komennot/
miika@UbuntuServer:/srv/salt/komennot$ ls
hei.sh
miika@UbuntuServer:/srv/salt/komennot$ 
```
Kaikki oli tallella. Sitten tein init.sls tiedoston komennot -kansioon, joka luo sille osoitetun tiedoston Salt masterin kansiosta ja tekee tiedostosta ajettavan; orjan /usr/local/bin kansioon.

```bash
miika@UbuntuServer:/srv/salt/komennot$ sudoedit init.sls

NANO:
/usr/local/bin/hei.sh:
  file.managed:
    - source: salt://komennot/hei.sh
    - mode: '0755'
```
Komennolla `stat hei.sh` pystyi näkemään, millä oikeuksilla tiedosto toimi, kun sitä kokeilin aikaisemmassa vaiheessa, joten mode kohtaan tulee sama numero:
```bash
miika@UbuntuServer:/srv/salt/komennot$ stat hei.sh 
  File: hei.sh
  Size: 35        	Blocks: 8          IO Block: 4096   regular file
Device: fd00h/64768d	Inode: 524456      Links: 1
Access: '(0755/-rwxr-xr-x)'  Uid: (    0/    root)   Gid: (    0/    root)
```
Kaikki oli nyt valmista testaamista varten. Aloitin tyhjentämällä `/usr/local/bin` kansion.
```bash
miika@UbuntuServer:~$ cd /usr/local/bin
miika@UbuntuServer:/usr/local/bin$ sudo rm hei.sh 
miika@UbuntuServer:/usr/local/bin$ ls
miika@UbuntuServer:/usr/local/bin$ 
```
Kun kansio oli tyhjä, menin kotihakemistooni ja kokeilin ensin ajaa `hei.sh` komennon:
```bash
miika@UbuntuServer:~$ hei.sh
hei.sh: command not found
miika@UbuntuServer:~$ 
```
Ei toiminut (ei tietenkään koska juuri poistin kyseisen komennon). Kokeilin ajaa äsken tekemäni "komennot" -tilan paikallisesti komennolla: `sudo salt-call --local state.apply komennot`:

![2 (2)](https://user-images.githubusercontent.com/112076418/202862349-58a00773-2bc2-46fd-8ae9-33cf1324c275.png)

Homma näytti skulaavan, joten kokeilin ajaa tilan muillekkin orjille. Ensin kokeilin komentoa `hei.sh` orjakoneellani (Ubuntu Desktop).

![3](https://user-images.githubusercontent.com/112076418/202862462-fa2709ad-4b3a-4190-8ce6-cc122a26e635.png)

Ei toiminut (yllätys). Syötin Masterilla (UbuntuServer) seuraavan komennon aktivoidakseni "komennot" -tilan kaikille orjille: `sudo salt '*' state.apply komennot`

```bash
miika@UbuntuServer:~$ sudo salt '*' state.apply komennot
UbuntuDesktop:
----------
          ID: /usr/local/bin/hei.sh
    Function: file.managed
      Result: True
     Comment: File /usr/local/bin/hei.sh updated
     Started: 18:57:56.515967
    Duration: 54.003 ms
     Changes:   
              ----------
              diff:
                  New file
              mode:
                  0755

Summary for UbuntuDesktop
------------
Succeeded: 1 (changed=1)
Failed:    0
------------
Total states run:     1
Total run time:  54.003 ms
miika@UbuntuServer:~$ 
```
Ei virheilmoituksia, joten testasin komennon `hei.sh` uudestaan orjalla (UbuntuDesktop) ja katsoin vielä, että oikeudet ovat samat, jotka laitoin init.sls tiedostoon. ('0755')

![4](https://user-images.githubusercontent.com/112076418/202862697-f986a95f-fecf-4892-bffd-6f99ae12ea49.png)

![5](https://user-images.githubusercontent.com/112076418/202863053-3983aaea-db9b-4a6c-8944-5cfd70c836db.png)

-rwxr-xr-x  =  0755






### b) whatsup.sh. Tee järjestelmään uusi komento, joka kertoo ajankohtaisia tietoja; asenna se orjille. Vinkkejä: Voit näyttää valintasi mukaan esimerkiksi päivämäärää, säätä, tietoja koneesta, verkon tilanteesta...

### c) hello.py. Tee järjestelmään uusi komento Pythonilla ja asenna se orjille. Vinkkejä: Hei maailma riittää, mutta propellihatut saavat toki koodaillakin. Shebang on "#!/usr/bin/python3". Helpoin Python-komento on: print("Hei Tero!")

### d) Laiskaa skriptailua. Tee kansio, josta jokainen skripti kopioituu orjille.