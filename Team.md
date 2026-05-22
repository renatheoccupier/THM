---
id: Team
aliases: []
tags: []
---

# Team Write-Up

---

### Nmap (Just ignore the header)
![[Pasted image 20260515091650.png]]
> So fpt,ssh,and http really basic start well as usually and prefer check web first
> Deafult Apache web huh
![[Pasted image 20260515091909.png]]
> It seem really old update also but 2.4.41 i don't think it have good CVE, ok seem not worth to try so let's enum dir
![[Pasted image 20260515092712.png]]
> Seem like we don't get and thing good in here i will go for ftp if it don't have anything better we will deep dive to http service
> So we can't use anonymous to login huh hmm not interesting i dont want brute-force with no ideas like that
> Alright back to http service i want to check if it have any subdomain
