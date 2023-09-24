# DNS + ADDS Role  
**Learning about DNS**  
Overall, this lab was really long and I had some small issues here and there with some troubleshooting, but in the end, I got there and everything worked flawlessly. This made me feel really good to complete :D 

* First I went to the ad01 viewportal configuration settings and changed the network adapter to my LAN adapter I configured in the first lab.  
![](https://cdn.discordapp.com/attachments/251099589677940737/1155419784654106635/image.png)  

* Then I changed and logged into the administrator account.  
![](https://cdn.discordapp.com/attachments/251099589677940737/1155421141129773127/image.png)  

* Next I changed the ipv4 properties to the correct configuration. Which after a reboot, gave me internet connection.  
![](https://cdn.discordapp.com/attachments/251099589677940737/1155422308547178496/image.png)  
![](https://cdn.discordapp.com/attachments/251099589677940737/1155428369450680360/image.png)  
![](https://cdn.discordapp.com/attachments/251099589677940737/1155428799152930816/image.png)  

* Then I began, configured, and finished the installation of the active directory domain.  
![](https://cdn.discordapp.com/attachments/251099589677940737/1155429660272906240/image.png)  
![](https://cdn.discordapp.com/attachments/251099589677940737/1155431688780910723/image.png)

* Next I added a new forest root domain name, being ian.local, and completed another installation.  
![](https://cdn.discordapp.com/attachments/251099589677940737/1155439600353955860/image.png)  
![](https://cdn.discordapp.com/attachments/251099589677940737/1155440247283396679/image.png)  

* I then went to the DNS manager and created a new host, making it the fw01 server. With a reverse lookup zone of 10.0.5.0  
![](https://cdn.discordapp.com/attachments/251099589677940737/1155443301038702643/image.png)  
![](https://cdn.discordapp.com/attachments/251099589677940737/1155443925557985300/image.png)  
![](https://cdn.discordapp.com/attachments/251099589677940737/1155444171339989053/image.png)

* Then I added a reverse lookup zone ptr record of fw01 and ad01  
![](https://cdn.discordapp.com/attachments/251099589677940737/1155448202305208390/image.png)

* I created a new admin and normal user for the ian domain.
![](https://cdn.discordapp.com/attachments/251099589677940737/1155456012103467099/image.png)
![](https://cdn.discordapp.com/attachments/251099589677940737/1155456780944556103/image.png)

* Added wks01 to the DNS by changing 10.0.5.2 to 10.0.5.5 and proved it worked.
![](https://cdn.discordapp.com/attachments/251099589677940737/1155457545012518912/image.png)
![](https://cdn.discordapp.com/attachments/251099589677940737/1155458535824556092/image.png)

* The last changes I did to create the domain is to change the name and make wks a member of the ian domain.  
![](https://cdn.discordapp.com/attachments/251099589677940737/1155459035286491136/image.png)  
![](https://cdn.discordapp.com/attachments/251099589677940737/1155459313381408828/image.png)

* These are the tests done to show that wks has been added to the ian domain successfully.
![](https://cdn.discordapp.com/attachments/251099589677940737/1155475142818938930/image.png)
![](https://cdn.discordapp.com/attachments/251099589677940737/1155475182262177803/image.png)
![](https://cdn.discordapp.com/attachments/251099589677940737/1155475223542497290/image.png)


Overall, this lab was pretty long. But everything that was done in it was needed for further learning. I definitely learned a lot about DNS, being able to make my own domain myself today was huge for my learning process. Seeing the "Welcome to the ian domain." Felt really good as a finish line haha.