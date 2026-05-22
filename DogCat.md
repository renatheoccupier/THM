---
id: DogCat
aliases: []
tags: []
---

# DogCat Write Up

---

## Enumerate

### Nmap
> So let's start with nmap:
![[Nmap_DogCat.png]]
> So http and ssh so it focus in web vulnerability huh
> Let's see what that web have:
> `http://10.48.172.205/?view=cat` parameter huh interesting, so try some IDOR
> this seem like it have filter if that parameter contain cat or dog it will accept 
 ![[Pasted image 20260320222124.png]]
