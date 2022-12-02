### x) Lue ja tiivistä (muutamalla ranskalaisella viivalla per artikkeli, poimi esim itsellesi keskeisimmät komennot)

**[Karvinen 2017: Vagrant Revisited – Install & Boot New Virtual Machine in 31 seconds](https://terokarvinen.com/2017/04/11/vagrant-revisited-install-boot-new-virtual-machine-in-31-seconds/)**

- Artikkelissa pika-ohje virtuaalikoneen asennukseen Vagrantilla. 
Kolmella komennolla komennolla virtuaalikone pystyssä ja hallinnassa:
```
$ vagrant init debian/bullseye64
$ vagrant up
$ vagrant ssh
```
- Virtuaalikoneen ja sen tiedostojen tuhoaminen yhdellä komennolla: `$ vagrant destroy`

- Artikkelissa on linkki Teron Karvisen toiseen artikkeliin, joka sisältää paljon hyödyllisiä ohjeita, esimerkiksi kuinka asentaa Vagrantilla orjakone ja määrittää sille masteri valmiiksi.

**[Karvinen 2021: Two Machine Virtual Network With Debian 11 Bullseye and Vagrant ](https://terokarvinen.com/2021/two-machine-virtual-network-with-debian-11-bullseye-and-vagrant/)**

- Artikkelissa on ohjeet ja linkit Vagrantin ja VirtualBoxin asennukseen. 
- Vagrant ja VirtualBox Windowsille: https://developer.hashicorp.com/vagrant/downloads & https://www.virtualbox.org/wiki/Downloads
- Vagrant ja VirtualBox Linuxille: `$ sudo apt-get install vagrant virtualbox`
- Sisältää ohjeet ja Vagrantfile tiedoston, jonka avulla voidaan määritellä asennettavaksi kaksi virtuaalikonetta.

**[Karvinen 2018: Salt Quickstart – Salt Stack Master and Slave on Ubuntu Linux](https://terokarvinen.com/2018/salt-quickstart-salt-stack-master-and-slave-on-ubuntu-linux/)**

- Ohjeet Saltin asennukseen ja siihen, kuinka viritetään herra ja orja, niin että saadaan orja vastaamaan herran käskyihin. 

Lyhykäisyydessään:
```
slave$ sudoedit /etc/salt/minion

master: 10.0.0.88
id: tero

slave$ sudo systemctl restart salt-minion.service

master$ sudo salt-key -A
Unaccepted Keys:
tero
Proceed? [n/Y]
Key for minion tero accepted.
```
&nbsp;
--
&nbsp;

Lähdin seuraavien harjoitusten tekemiseen Tero Karvisen 1.12.2022 pidetyn [Palvelinten hallinta](https://terokarvinen.com/2022/palvelinten-hallinta-2022p2/?from=MoodleNews) -kurssin oppitunnin pohjalta. Apuna muistiinpanot ja aiemmin tunnilla tehdyt tehtävät. Harjoituksissa käytin ympäristönä omaa pöytäkonetta, jossa on Windows 10, sekä VirtualBoxin kautta Ubuntua (22.04.1 LTS).

### a) Hello Vagrant. Asenna virtuaalikone Vagrantilla.

Minulla oli Vagrant jo asennettuna ennen tehtävän aloittamista. Sen sai ladattua ja asennettua osoitteesta: https://developer.hashicorp.com/vagrant/downloads \
Host koneena toimi pöytäkoneeni, jossa on Windows 10, joten nämä tehtävät on tehty PowerShellillä. 

Aloitin tekemällä kansion tulevalle virtuaalikoneelle.
```
PS C:\users\MilDerP> mkdir vagrantVM
PS C:\users\MilDerP> cd vagrantVM
PS C:\users\MilDerP\vagrantVM> ls
PS C:\users\MilDerP\vagrantVM>
```
Yhden virtuaalikoneen asennus onnistui ensin valitsemalla boxi. Valitsin debian/bullseye64 -boxin.
```
PS C:\users\MilDerP\vagrantVM> vagrant init debian/bullseye64
A `Vagrantfile` has been placed in this directory. You are now
ready to `vagrant up` your first virtual environment! Please read
the comments in the Vagrantfile as well as documentation on
`vagrantup.com` for more information on using Vagrant.
PS C:\users\MilDerP\vagrantVM> ls

    Directory: C:\users\MilDerP\vagrantVM

Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----         02-Dec-22     20:45           3093 Vagrantfile

PS C:\users\MilDerP\vagrantVM>
```
Komento loi boxille konfiguraatiotiedoston, johon ei tässä tehtävässä tarvinnut koskea. Koneen asennus ja käynnistys onnistui komennolla: `vagrant up`


![1](https://user-images.githubusercontent.com/112076418/205385373-8c7c4d1d-3b2f-4ec5-af1c-66c9327c8a89.png)


Ylläolevan tapahtumalokin mukaan kone on nyt lisätty VirtualBoxiin, joten tarkistin asian kurkistamalla VM manageriin:


![VagrantVM](https://user-images.githubusercontent.com/112076418/205385392-71b5a965-e26b-431b-95b8-550534bbc2b6.png)


VagrantVM virtuaalikone oli ilmestynyt! Seuraavaksi kokeilin ottaa koneeseen yhteyden ssh:lla:


![vagrantSSH](https://user-images.githubusercontent.com/112076418/205385412-80d9ee18-8ce4-4b94-8afc-0007f7638114.png)


Virtuaalikone asennettu ja yhteys muodostettu onnistuneesti. Nyt minulla oli käytössä Debian virtuaalikone, jonka luominen onnistui kolmella komennolla!
```
$ vagrant init debian/bullseye64
$ vagrant up
$ vagrant ssh
```
