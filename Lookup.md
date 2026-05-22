![[Pasted image 20260501131400.png]]
> Honestly i don't really understand watafuk is this so i let chat gpt explain it and we just need focus on
> ![[Pasted image 20260501132709.png]]
> if you run that program you will see they already say what we need :v 
> ![[Pasted image 20260501133047.png]]
> see `id` command it will print 'uid=33(www-data) bla bla' that command above just take www-data for user's parameter then use it like `cat /home/<user>/.passwords` so the idea in here is we have to fake or change our uid to think uid cause he have .passwords file if you check think home directory
> and i don't really know if we can do it but linux so customisation i guess we can and it .... fairly simple with some google search (chat gpt maybe take less time but i well don't really  want to relize it much so... when i search gemini pop-up and say the think i need what a good AI:)))
> Anyway not like i think we don't need to change any config file invole to id we just need to mimic the same id file make it print to screen what we want then that pwn file will take it and wow what a great idea
> so simple we need to make file with same name id and that file need to print id of think simple right, idk why vim such so terrible in here, it not have nvim... well then use echo or cat instead of that file will look like this![[Pasted image 20260501135942.png]]
> actually i think we just need uid is enough but i copy all id of think, alright don't forget let's it executable then we need the system now execute our id file instead of the system one ![[Pasted image 20260501140407.png]]
> with `export PATH=.:$PATH` this command tell the system check this `.`(current folder) first ex: when you use `id` i will check `.` first if it see id file aha there we are it will execute it first
> With that all set now we can run `/usr/sbin/pwm` again and... tf list passwords hzz, and `su` is not found tf i see it in linpeas... oh the **PATH** well ok we need change it to normal by `echo $PATH` in your own linux and copy it mine is really long may be i mess up it usually like `PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin` this so other way is just kill that session any create new what a good idea
> Trust me or not i really try crack password manually 20 times or more cause i try so random until get it and realize why don't brute it, it have ssh running fk stupid (well hydra maybe bad when using again web but with ssh ftp smb i never fail)
> Alright now privesc ![[Pasted image 20260501142502.png]]
> I check sudo -l and we have `/usr/bin/look` hmm nerve hear what is do let's me see ![[Pasted image 20260501142729.png]]
> Hmm that mean it can print whole file involve to keyword? hmm okay let's ask chat gpt sense, so it is grep but just print 1 world oh i remember grep can made root shell so maybe that one can do the same thing
>  Yeb it same like grep in [GTOBins](https://gtfobins.org/gtfobins/look/) so we can read any file so yeah ssh i don't forget you this time okay let's try ![[Pasted image 20260501144706.png]]
> It will be like `sudo /usr/bin/look '' /root/.ssh/id_rsa` here we go copy it save to file remember change file permission to 600 `chmod 600 <file>` then `ssh -i <file> root@lookup.thm` and got root.txt
> Thank you for linstening :>