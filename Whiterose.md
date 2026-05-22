---
id: Whiterose
aliases: []
tags: []
---

# Whiterose Note

---

## Enumerate

### Nmap
> Alright let's start with nmap first
![[Pasted image 20260401201758.png]]
> So ssh and http huh hmm nginx 1.14.0 may it have CVE but first i think we better check web itself first
> Since it don't have much to say in main page so i will try web enum

#### Feroxbuster
> Hmm nothing and seem nignx  not being vulnerabilities so i check the tryhackme again and
![[Pasted image 20260401203130.png]]
> This for ssh? Nope
> So what now huh may be i need to try bigger wordlists
> And nope.... what im not doing yet page source, dir, vuls, sub-domain oh not yet

#### Ffuf
> `ffuf -w /usr/share/wordlists/seclists/Discovery/DNS/subdomains-top1million-110000.txt -u http://cyprusbank.thm/ -H "Host:FUZZ.cyprusbank.thm" -fs 57`
 ![[Pasted image 20260401211545.png]]
> Well i better remember check sub-domain also good check it then
> Then i try go to admin.cyprusbank.thm but freaking can't connect, after awhile i realize i need to change `/etc/hosts` my bad, alright change it and here we go
> Login page huh hmm i try few nah i even doubt if the cred is tryhackme is used to it and boom i don't think they use space in username hzzz
> Look at that
![[Pasted image 20260401213223.png]]
> Great `**Gayle Bev**` and `p~]P@5!6;rs558:q` huh let's try it (hmm if you don't find it that is IDOR? anyway try `http://admin.cyprusbank.thm/messages/?c=0` and you will see)
> I even change password of target and then realize i can see his phone what a convenience
> So what now hmm since i don't find anything more? May be that creds can use for ssh? Let's try some, well i don't think it work and brute-force is not good options also maybe i miss in some where, maybe that is setting at first i think it for change password of target to get his phone but seem not so hmm im not test basic XSS in here yet
