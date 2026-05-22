---
id: YearOfTheRabbit
aliases: []
tags:
  - Easy
---

# Year Of The Rabbit Note

---

### Enumerate

#### Nmap
> Okay let's see what we can get with Nmap
![[Pasted image 20260312221253.png]]
> Another Linux OS and 3 port open huh, ftp not allow anonymous maybe, apache web hmm alright let see if ftp allow anonymous
> Good new it not so let see we can do anything with that web, yeah default apache web


#### Feroxbuster
> `feroxbuster -u http://$IP -w /usr/share/wordlists/seclists/Discovery/Web-Content/DirBuster-2007_directory-list-lowercase-2.3-small.txt`
![[Pasted image 20260312222419.png]]
> Yeah Rick Roll and nothing bruh
> no idea maybe try some wordlists bigger
> even lager i found nothing but Rick Roll
> hmm OpenSSH 6.7 and Apache 2.4.10 not have any specify vulnerability worth to tryh so what then don't say that Rick Roll have something huh:v, oh i forgot style.css but i see nothing hmm stuck
> After try some vulnerability i come to official write-up and good new that Rick Roll have nothing but bad new i miss something in style.css
![[Pasted image 20260312225142.png]]
> OMG for real, oh so something off he say is here mean that `text/css` ???
![[Pasted image 20260312225251.png]]
> `text/css` is the **MIME type** for CSS files it seem normal hmm i see some other write up but they say nothing about it so maybe it normal, so the hunch huh but when it have so little thing we need to be check everything so carefully
> Follow that new link and it showing up alert box
![[Pasted image 20260312230301.png]]
> And Rick Roll again ☺ at lease he advice so let turn off javascript ?
![[Pasted image 20260312230839.png]]
> So... listen that RickRolled.mp4... "I put you out of your misery 'noise sound', you're looking in the wrong play"... and i got trolled 3 time so far :)
> So to turn off Javascript i need to go to `about:config` and make javascript.enabled false (new thing take note)
> Hmm even after turn off it i don't see anything special, weird let try if we can get anything special with the burp  oh hidden_folder=/WExYY2Cv-qU good let't check it... so it redirect again to RickRolled bruh i don't know how much i have been Rick Rolled so turn off javascript again and yeah get image well at lease it not Rick Rolled
![[Hot_Babe.png]]
> Let's see what special in this image `binwalk`, `exiftool`, `strings` got ya
![[Pasted image 20260313191057.png]]
> So creds for ftp nice let's move to ftp phase

#### FTP
> `hydra -l ftpuser -P passwd.txt $IP ftp`
> -> `[21][ftp] host: 10.49.139.71   login: ftpuser   password: 5iez1wGXKfPKQ`
> `ftp $IP` username: ftpuser and passwd: 5iez1wGXKfPKQ
> `lftp -u ftpuser,5iez1wGXKfPKQ $IP` : yeah mad problem with ftp anyway we got Eli's_Creds.txt good that thing will be ssh creds for sure
> Oh Brainfuck encode (such a good name for this) decode it and we have this creds 
> 	User: eli
> 	Password: DSpDiM1wAEwid
> Alright login to ssh and get user flag
> `find / -name user.txt 2>/dev/null`: and... /home/gwendoline/user.txt gwendoline ??? so we have to switch to that user or get root :)
![[Pasted image 20260313195845.png]]
> Then i guess it's clue hmm s3cr3t huh so let't try find it `find / -name s3cr3t 2>/dev/null` and oh `/usr/games/s3cr3t` i don't think it will be like that alright let's see what it have
![[Pasted image 20260313200318.png]]
> Yeah password for gwendollin is MniVCQVhQHUNI and boom userflag good
> ` (ALL, !root) NOPASSWD: /usr/bin/vi /home/gwendoline/user.txt` vi ? it vim ???
> Alright privilege escalation
> 	`sudo -u#-1 /usr/bin/vi /home/gwendoline/user.txt` using this and let's see `:!whoami` root yeah got ya

> [!NOTE]
> `sudo -u#-1` is a special numeric user ID trick in sudo
> `-u` -> run command as another user
> `#`  ->  indicates a numeric UID instead of username
> `-1` -> UID -1 (In older `sudo` versions, UID -1 wraps to 4294967295, which sometimes gets treated like UID 0 (root) internally. This created privilege-escalation tricks or vulnerabilities)
