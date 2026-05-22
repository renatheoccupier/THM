---
id: Wonderland
aliases: []
tags:
  - Medium
---

# Wonderland Note

---

## Enumerate

### Nmap
> Let's see which can find with Nmap
![[Wonderland_Nmap1.png]]

> So this machine is Linux OS and have 2 port open **SSH** and **HTTP**
> Hmm http using Golang? I don't know what is this so let's check it

> [!Note]
> Golang (Go) is programming language create by Google, it like simple like Python but fast as fuck like C

### Feroxbuster
> Let's enumerate directory
> After a while i see interesting thing it just stack up by word /r/a/b/ huh
> `feroxbuster -u http://$IP/r/a/b/b/i -w /usr/share/wordlists/seclists/Discovery/Web-Content/DirBuster-2007_directory-list-lowercase-2.3-small.txt`
![[Wonderland_dir.png]]
> So it end up with t oh it is make the word ***rabbit*** that that is follow the rabbit meaning huh interesting but i not get it yet, hmm let see what we get
> `/`: "Curiouser and curiouser!" cried Alice (she was so much surprised, that for the moment she quite forgot how to speak good English)
> `/r`: "Would you tell me, please, which way I ought to go from here?"
> `/a`: "That depends a good deal on where you want to get to," said the Cat.
> `/b`: "I don’t much care where—" said Alice.
> `/b`: "Then it doesn’t matter which way you go," said the Cat.
> `/i`: "—so long as I get somewhere,"" Alice added as an explanation.
> `/t`: this one i see something interesting in resource
![[Pasted image 20260312211746.png]]
> alice:HowDothTheLittleCrocodileImproveHisShiningTail no idea i don't read or watch **"Alice in Wonderland"** yet
