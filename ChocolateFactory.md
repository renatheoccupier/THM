---
id: ChocolateFactory
aliases: []
tags: []
---

# Chocolate Factory Write-Up

---

### Enum
> Ok let's see what we have in here
![[Pasted image 20260519185703.png]]
> Okay we have ftp, ssh, and http other not ussually see though, so as usually we go for http
> ![[Pasted image 20260519190048.png]]
> Just validate.php that is alert box appear when make incorrect creds hmm version is 2.4.41 apache so quite solid i will check ftp first
> ![[Pasted image 20260519190452.png]]
> Good we can use Anonymous ![[Pasted image 20260519190621.png]]
> and we can get a picture i guess that is steganographic picture i should be
> ![[Pasted image 20260519190829.png]]
> that seem base64 encode? Yeah that is the file is /etc/shadow quite weird though hmm time to brute-force it should be fast
> hmm i brute it but can't use that pass for ssh but that for web and the web will use to earn reverse shell well at this point what is the key they mention? Maybe the file name key_rev_key?
> That file is binary file so we will use ghidra to restore it but idk why ghidra disappear wtf
> ![[Pasted image 20260519203506.png]]
> omg it take so long time for ghidra anyway we get the key i think that key is real charlie password but not if you spend time do decrypt it then it waste time, well we can get public ssh key in charlie home directory so..hzz
> With root it quite simple cause that is vi
> ![[Pasted image 20260519204758.png]]
> So we just need to run `sudo /usr/bin/vi` then `:!/bin/bash` to get root shell normal we will have root.txt but here we have python code hmm so this is key for?
> ![[Pasted image 20260519205250.png]]
> Hmm so we need encode it?
> ![[Pasted image 20260519210221.png]]
> Well i ask chatgpt to fix code then run it in my own and get flag well okay good