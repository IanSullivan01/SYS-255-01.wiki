# Lab 01 | Environment Setup
**This is my first week in SYS-255!**  
Throughout this lab, I had little to no difficulties, until I had to add my user to the administrator group as I will talk about later in this wiki.  

* First I connected to the Champlain Networks through VMWare Horizons and once there, I logged into viewportal and found my VMs I will use this semester.  
![](https://cdn.discordapp.com/attachments/251099589677940737/1154331760918806548/image.png)

* Next I setup the network wires for fw01, making sure I had WAN and LAN correct.  
![](https://cdn.discordapp.com/attachments/251099589677940737/1154332942206775348/image.png)

* Then I powered on fw01 and began changing the settings around for the networks. It was simple enough for me.  
![](https://cdn.discordapp.com/attachments/251099589677940737/1154334204700663838/image.png)

* I checked that both MAC addresses for WAN and LAN were correct and matched up. They did.  
![](https://cdn.discordapp.com/attachments/251099589677940737/1154334707664822303/image.png)  
![](https://cdn.discordapp.com/attachments/251099589677940737/1154334914200735794/image.png)

* After finishing the configuration settings, I then moved on to wks01.  
![](https://cdn.discordapp.com/attachments/251099589677940737/1154335651089625129/image.png)  

* I changed the computer's name to my own  
![](https://cdn.discordapp.com/attachments/251099589677940737/1154336176728178719/image.png)

* Here is where I had issues and it halted the progress of the lab. I was unable to assign myself to the administrator group. It would say that the group did not exist. I troubleshooted fully online and could not find out why it was saying this.  
I then came back to the lab a while after and fully redid it, the only change I made was to the username. I went from it being ian.sullivan-loc to ian.sullivan**01**-loc, which may have been the issue because my teacher assigned the admin group only to ian.sullivan01.  
Nonetheless, I was able to successfully add my user to the admin group after redoing the whole lab.  
![](https://cdn.discordapp.com/attachments/251099589677940737/1154336390096617483/image.png)

* The rest of the lab was smooth sailing. Here's where I tested that the name changes worked.  
![](https://cdn.discordapp.com/attachments/251099589677940737/1154337701013770250/image.png)

* I then changed the properties for Internet Protocol Version 4 to the correct ones. While doing so, I had to learn where to find these properties. I ended up learning that they could be located in the ethernet config settings in the control panel.  
![](https://cdn.discordapp.com/attachments/251099589677940737/1154338072121573436/image.png)

* I was able to access and log into Pfsense and go through the setup wizard to configure it all correctly.  
![](https://cdn.discordapp.com/attachments/251099589677940737/1154338342104727615/image.png)  
![](https://cdn.discordapp.com/attachments/251099589677940737/1154338452305879070/image.png)

* After doing all that, I finished the testing that everything was set up through the deliverables.  
Overall, this was an easy lab with an unfortunate error that was only solved by going through the whole lab from start to finish again. I did learn a lot and was glad that I could finally setup my environment. Excited about what I'll be doing with it.