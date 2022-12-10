### Own Salt project

My idea for the project was to come up with a [Salt](https://saltproject.io/) state that gives you good starter-pack of applications for everyday life. I knew that time was limited, so I chose to start with **Firefox-ESR**, **uBlock** and **Discord**. Im using these applications everyday for studying, working and during my free time, and would wish that every computer in the world would have them installed by default. 

Im doing and testing this project with Debian 11, and Ubuntu 22.04.1 LTS.

This project is done for the course [Configuration Management Systems](https://terokarvinen.com/2022/palvelinten-hallinta-2022p2/?from=MoodleNews) by Tero Karvinen

***
### Installing by hand

I started my project by installing everything first manually. That way I have an idea how the installation is done in the salt state. I started first with Debian 11. Eventhough the default web browser in Debian's GNOME environment is Firefox, I decided to start clean from the start by unistalling Firefox-ESR and its files with the command: `$ sudo apt autoremove --purge firefox-esr` 

Now Im working from the start so lets begin!

![kuva](https://user-images.githubusercontent.com/112076418/206847983-8ddc228f-28f0-4289-ab7c-23687798fe9a.png)


I went on and installed Firefox-ESR back:
```bash
pinokkio@debian:~$ sudo apt install firefox-esr
```
![kuva](https://user-images.githubusercontent.com/112076418/206848957-a644621a-85e1-43ab-9549-f6251b8015f2.png)

Firefox-ESR installed. Next step is to add uBlock extension to it. I have personal experience of using uBlock in all of my computers so I know that it is installed if there is a red shield in top rigth corner on the browser.

![noublock](https://user-images.githubusercontent.com/112076418/206849230-fca1580b-46d1-419b-9e39-6311bf518422.png)

I went to google and found out from [package.debian.org](https://packages.debian.org/bookworm/webext-ublock-origin-firefox) that there is a package called webext-ublock-origin-firefox, so I tried to install that.
```bash
pinokkio@debian:~$ sudo apt install webext-ublock-origin-firefox
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
Suggested packages:
  ublock-origin-doc
The following NEW packages will be installed:
  webext-ublock-origin-firefox
0 upgraded, 1 newly installed, 0 to remove and 0 not upgraded.
Need to get 0 B/2054 kB of archives.
After this operation, 11.0 MB of additional disk space will be used.
Selecting previously unselected package webext-ublock-origin-firefox.
(Reading database ... 149185 files and directories currently installed.)
Preparing to unpack .../webext-ublock-origin-firefox_1.42.0+dfsg-1~deb11u1_all.d
eb ...
Unpacking webext-ublock-origin-firefox (1.42.0+dfsg-1~deb11u1) ...
Setting up webext-ublock-origin-firefox (1.42.0+dfsg-1~deb11u1) ...

```
Package found and installation done! And the result is:

![kuva](https://user-images.githubusercontent.com/112076418/206850501-9e78ae47-37d0-4e3d-9d33-0d2248cb973a.png)

Now that Firefox-ESR and uBlock are working, one thing that must be done is to set default startup page to google.com because of its ease of access to stuff like gmail, drive, youtube, maps and more. Its good stuff to have them available on browser startup instead of having to navigate to google.com everytime. 

For this task, I used Tero Karvinen's [Firefox System Wide Settings – /etc/firefox/syspref.js](https://terokarvinen.com/2016/firefox-system-wide-settings-etcfirefoxsyspref-js/) article I found out by googling. 

I started by going into the directory:
```bash
pinokkio@debian:~$ cd /etc/firefox-esr/
pinokkio@debian:/etc/firefox-esr$ ls
firefox-esr.js
pinokkio@debian:/etc/firefox-esr$ sudo nano firefox-esr.js 
```
![kuva](https://user-images.githubusercontent.com/112076418/206851512-90bea195-a27a-4cab-a6cd-c4501cfba3b4.png)

Good news, looks like I'm in the rigth place! \
I tried adding line `pref('browser.startup.homepage', "http://google.com/ncr");` to the file

![kuva](https://user-images.githubusercontent.com/112076418/206851685-3cf8ee7f-e918-45b3-9372-6bae8c7b601a.png)

Saving and exiting.. and to see the result if something happened or not, I opened Firefox:

![kuva](https://user-images.githubusercontent.com/112076418/206851758-32ef110e-a204-48a4-be3f-3b68273a7c49.png)

YES! Homepage is now google.com like I wanted. Now I have Firefox and uBlock with google.com as a default startup page. \
I made a backup of firefox-esr.js file to my home directory, so I can use it later in the automating part.
```bash
pinokkio@debian:/etc/firefox-esr$ sudo cp firefox-esr.js ~/
```

Next up is to download and install Discord. \
I first tried to install discord with `sudo apt install discord` to see if there are packets available for discord:
```bash
pinokkio@debian:~$ sudo apt install discord
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
E: Unable to locate package discord
pinokkio@debian:~$ 
```
Nope, there are not. I went on to [Discord](https://discord.com/)s homepage and in the frontpage there is a download link for Linux. \
I chose the deb file.

![kuva](https://user-images.githubusercontent.com/112076418/206852177-9723334c-b824-44de-9524-a11c2dffb626.png)

I went on to see the Downloads folder in terminal:

![kuva](https://user-images.githubusercontent.com/112076418/206852293-b0b422a7-a1e6-4692-a30f-1822cd2d5849.png)

I moved the discord.deb file to /home directory so that it is accessible to other users for later when creating the salt state.
```bash
pinokkio@debian:~/Downloads$ sudo mv discord-0.0.22.deb /home
pinokkio@debian:~/Downloads$ ls /home
discord-0.0.22.deb  pinokkio
```

To install the deb file, I used `sudo dpkg -i /home/discord-0.0.22.deb`:
```bash
pinokkio@debian:~$ sudo dpkg -i /home/discord-0.0.22.deb
Selecting previously unselected package discord.
(Reading database ... 149621 files and directories currently installed.)
Preparing to unpack /home/discord-0.0.22.deb ...
Unpacking discord (0.0.22) ...
dpkg: dependency problems prevent configuration of discord:
 discord depends on libgconf-2-4; however:
  Package libgconf-2-4 is not installed.
 discord depends on libc++1; however:
  Package libc++1 is not installed.

dpkg: error processing package discord (--install):
 dependency problems - leaving unconfigured
Processing triggers for gnome-menus (3.36.0-1) ...
Processing triggers for desktop-file-utils (0.26-1) ...
Processing triggers for mailcap (3.69) ...
Errors were encountered while processing:
 discord
pinokkio@debian:~$ 
```
As the above shows, I got few errors while installing Discord but it still installed Discord and an icon appeared on apps bar. \
I went on to google to find out about the errors and found similiar situations pretty fast ([for example](https://stackoverflow.com/questions/53343241/dependency-problems-leaving-unconfigured)). To install the missing depencencies just incase:
```bash
pinokkio@debian:~$ sudo dpkg --configure -a
dpkg: dependency problems prevent configuration of discord:
 discord depends on libgconf-2-4; however:
  Package libgconf-2-4 is not installed.
 discord depends on libc++1; however:
  Package libc++1 is not installed.

dpkg: error processing package discord (--configure):
 dependency problems - leaving unconfigured
Errors were encountered while processing:
 discord

pinokkio@debian:~$ sudo apt-get -f install
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
Correcting dependencies... Done
The following additional packages will be installed:
  gconf-service gconf2-common libc++1 libc++1-11 libc++abi1-11 libgconf-2-4
Suggested packages:
  clang
The following NEW packages will be installed:
  gconf-service gconf2-common libc++1 libc++1-11 libc++abi1-11 libgconf-2-4
0 upgraded, 6 newly installed, 0 to remove and 0 not upgraded.
```
Discord installed and it works!

![kuva](https://user-images.githubusercontent.com/112076418/206852960-1b9f2a5f-dd2e-4927-a4bd-932df03dd8b4.png)

Thats everything installed manually, next up is the most challening part: creating a salt state to do all this. \
Before that its time to unistall everything I just did: 
```bash
pinokkio@debian:~$ sudo apt-get autoremove --purge -y firefox-esr webext-ublock-origin-firefox discord
```

***
## Automating the installing process (Creating salt state to install the apps)

Im doing this part piece by piece to minimize errors and to help troubleshoot problems if they happen to occur.

I started by creating a folder called Starterpack inside /srv/salt path and navigating there.
```bash
pinokkio@debian:~$ sudo mkdir /srv/salt/Starterpack
pinokkio@debian:~$ cd /srv/salt/Starterpack/
pinokkio@debian:/srv/salt/Starterpack$ 
```
### Firefox, uBlock and setting up homepage

I started by creating a simple init.sls file in /srv/salt/Starterpack, containing only firefox installation:
```bash
pinokkio@debian:/srv/salt/Starterpack$ sudoedit init.sls
```
![kuva](https://user-images.githubusercontent.com/112076418/206855305-fa1ca25e-fd66-4454-afdd-24d6a03cb3e6.png)

Time to test. I'll do all tests first locally.

Before applying the state I did not have firefox:

![206847983-8ddc228f-28f0-4289-ab7c-23687798fe9a](https://user-images.githubusercontent.com/112076418/206855694-eb201649-580b-439a-9ac5-0c6b691a2a50.png)

After applying the state with command: `sudo salt-call --local state.apply Starterpack`

![206848957-a644621a-85e1-43ab-9549-f6251b8015f2](https://user-images.githubusercontent.com/112076418/206855734-e2c015d1-ab08-4f93-b504-07bfebd6fefe.png)

Firefox installation done. \
Next is uBlock.

Continuing to use the same logic with this one:
```bash
pinokkio@debian:/srv/salt/Starterpack$ sudoedit init.sls 
```
![kuva](https://user-images.githubusercontent.com/112076418/206856002-feafc2fb-7337-417b-b26e-6202fbe51383.png)

Before applying the state I did not have ublock:

![noublock](https://user-images.githubusercontent.com/112076418/206856389-aa4e6978-792d-446e-9238-74c3ad7be653.png)

After applying the state with command: `sudo salt-call --local state.apply Starterpack`

![206856209-57d4fca0-be54-4b26-9565-20deac18c009](https://user-images.githubusercontent.com/112076418/206856292-541410be-1161-42d2-88b7-05b7637844fe.png)

Done! Now to setup the startup page Im going to need the file from /etc/firefox-esr which has the settings I had set on the first part when installing everything manually.  Good for me, I copied it to my home folder so I dont have to do that again. Next I'll move that file to /srv/salt/Starterpack
```bash
pinokkio@debian:~$ sudo mv firefox-esr.js /srv/salt/Starterpack/
pinokkio@debian:~$ ls /srv/salt/Starterpack/
firefox-esr.js  init.sls
pinokkio@debian:~$
```
And back to editing the init.sls file..
```
pinokkio@debian:~$ cd /srv/salt/Starterpack/
pinokkio@debian:/srv/salt/Starterpack$ sudoedit init.sls 
```
![kuva](https://user-images.githubusercontent.com/112076418/206857001-cdfc5ea5-b6c5-4241-bf0c-5cf30acf96af.png)

Now when I run the state, it should create the file firefox-esr.js I had moved to Starterpack folder to /etc/firefox-esr/ folder and homepage should be set to google.

Before applying the state my homepage was not google:

![kuva](https://user-images.githubusercontent.com/112076418/206857112-e47d278a-e39a-4176-97c6-9af3473389ab.png)

After applying the state with command: `sudo salt-call --local state.apply Starterpack`

![kuva](https://user-images.githubusercontent.com/112076418/206857188-35c6d2e3-b815-4ace-aa08-87a5a8b2476b.png)

Done! Everything related to Firefox works and below is a recap of all of the states.

![kuva](https://user-images.githubusercontent.com/112076418/206857283-cfc99770-e9eb-4bcb-b245-dc68cebbce8f.png)

### Discord


















