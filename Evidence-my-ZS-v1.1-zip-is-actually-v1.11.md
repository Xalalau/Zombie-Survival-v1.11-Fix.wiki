# My files

MOHAA2002 (Soldier) provided almost all the files for this project, including the ZS v1.1 zip:

https://github.com/MOHAA2002/zombiesurvival-archive

https://github.com/MOHAA2002/zombiesurvival-map-archive-update

Special thanks to Yushe, who also had access to all of this and maintains a fixed and improved classic version of ZS. Join ToxicGaming to play his version every weekend: https://discord.gg/mK2swJUZVf

# Search - First day

@therealsoldier I think the zip you sent me is actually v1.11 and not v1.10.

Look at this: https://web.archive.org/web/20080927081459/http://forums.facepunchstudios.com/showthread.php?t=305020&page=45

It's the official v1.11 announcement, where JetBoom says in his post this version will fix "all of the above bugs". If we take a look at the posts above his, they are exactly what the changelog describes as having changed. His post:

![image](https://github.com/Xalalau/Zombie-Survival-v1.11-Fix/assets/5098527/524bd38f-4232-4d38-a345-fbec6d57748c)

Changelog:
```
Current Version: 1.11

= Changes =

1.1 > 1.11
* Fixed poison headcrab having an error when hitting people.
* Fixed Crossbow not firing.
* Fixed a client-side error that would show up when the round ended.
```

3rd bug (Matches ``* Fixed poison headcrab having an error when hitting people.``):

![image](https://github.com/Xalalau/Zombie-Survival-v1.11-Fix/assets/5098527/ae8f094a-f4ed-4cd1-9e92-13d07ed96a2e)

But my init.lua line 53 looks fine to me... When I was trying to find this error, I ended up fixing this other one and thinking I had followed the log correctly:
``weapons/weapon_zs_poisonheadcrab/init.lua:72: attempt to perform arithmetic on global 'damage' (a nil value)``
And by that I mean, when I attack another player with the poison headcrab (leaping) no more errors occur. I guarantee that my line 53 is executed and ok.

2nd bug (Matches ``* Fixed Crossbow not firing.``):

![image](https://github.com/Xalalau/Zombie-Survival-v1.11-Fix/assets/5098527/d22a1f1b-642f-45ce-be39-c7c027e0999d)

Then again my crossbow works perfectly for me.

Finally, the 1st bug also supports my theory (Matches ``* Fixed a client-side error that would show up when the round ended.``):

![image](https://github.com/Xalalau/Zombie-Survival-v1.11-Fix/assets/5098527/eb7203b1-59b3-4bbe-b9ea-c638d2e63640)

The line ``timer.Simple(INTERMISSION_TIME * 0.4, gmod.BroadcastLua, "OpenVoteMenu()")`` broadcasts a client function call during intermission, which will generate clientside errors due to the menu being an unreleased addon.

Well, I can find this line commented in v1.05 Fix (is this part of the fix after all?) and the menu doesn't actually exist in the code.

![image](https://github.com/Xalalau/Zombie-Survival-v1.11-Fix/assets/5098527/fd2f26e1-adb3-4cb8-a8eb-f3aa8fa46da6)

But the line doesn't exist in my newer branch... It's already deleted (fixed):

![image](https://github.com/Xalalau/Zombie-Survival-v1.11-Fix/assets/5098527/17ba7912-d24e-4c07-94e6-02f3e9b1f304)

I believe this line existed in the real v1.10 and that you already had v1.11 this whole time! What do you think? This would explain why I'm having so much difficulty reproducing the errors.

Oh, and these discoveries occurred in the last 2 hours, I've been working all day (GMT-3).

Note: I'm using this GMod build: https://thepiratebay10.xyz/torrent/4857371/Garry_s_Mod_11_[Source_2007]_[Full_Rip]_[gmod]_by_Synapse

Just for testing, of course.

# Search - Second day

v1.10 was released on 03/10/2008 (mm/dd/yyyy)

```
https://web.archive.org/web/20080428080014/http://forums.facepunchstudios.com/showthread.php?t=305020&page=44
```

v1.11 was released on on 03/17/2008 (mm/dd/yyyy)

```
https://web.archive.org/web/20080927081459/http://forums.facepunchstudios.com/showthread.php?t=305020&page=45
```

So no file can be older than 03/10/2008 (and 03/17/2008, of course). But:

![image](https://github.com/Xalalau/Zombie-Survival-v1.11-Fix/assets/5098527/ad11ff62-f2e6-478b-b762-842bb0fe0475)

I carefully looked at the date of each file and the newest ones are right between 03/10/2008 and 03/17/2008
And guess what? This guy is not updated: 

![image](https://github.com/Xalalau/Zombie-Survival-v1.11-Fix/assets/5098527/cddc1f68-3f0b-4848-ad66-63a1de9fc040)

So JetBoom forgot to change the version number.
The newest file is from 03/17/2008 btw
That's it, I have enough evidence this is in fact v1.11
Sorry for the ping, I won't bother you two again with this @Soldier @Yushe

Bonus: v1.07 was released on 09/19/2007
```
https://web.archive.org/web/20071023150502/http://www.garrysmod.org/downloads/?a=view&id=21823
https://www.timeanddate.com/date/dateadded.html?d1=23&m1=10&y1=2007&type=sub&ay=&am=&aw=&ad=34&rec=
```
