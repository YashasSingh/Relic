# Relic

This project is a high teir multi-tool usb-c hub for the steamdeck, this project gets its name from cyberpunks in game item called the ["relic"](https://cyberpunk.fandom.com/wiki/Relic) my specific use case scenario is to access extra sd card, large and small and usb sticks and play the game at the same time. 

I spent a huge chunk of time working on high voltage sections so it should take 20v 1.5 amps with no sweat. If I routed everything properly it should transmit speeds around usb 4.0 type speed for the sd cards and usb 3.0 for the other ones. I'm super proud of the fact that the usbc charging port also works as both upsteam for high voltage and downstream for usb sticks in the future if they ever change to usb-c instead of usb-a

A rough explantion on how this works is that there are 4 ports into this and two main chips. GL3523-OTY3C is a usb-c hub that connects to directly upsteam to a usb c port that goes into the steam-deck, extra timing was spent making sure its not to big and doesnt irritate me during gameplay. Downsteam goes into a single usb-a 3.0 port, a usb-c port and the last chip, the GL3224-ONY04. There is a single usb-a 3.0 port meant for either a usb stick which should work with fast read/write speeds, good enough for gaming on smaller games anyways. The usb-c port is meant for charging at 20v-1.5 amps, its meant for the steam deck but it can also go reverse with the help of diodes and a specific set up I have, I wrote about it in the journal but i spent quite a lot of time on it. Lastly the last downstream connections is the GL3224-ONY04 this chip is meant for connnecting  usb-c to ssds, sd, emmc cards so anything in relation to storage. At this current project its meant for two sd cards, one normal factor and one micro factor.




## Further working on this project
This was worked on Easyeda pro so it should work if you download all files in the PCB subdirectory and loading it into [easy eda](https://easyeda.com/page/download)

## Further work
This is not a commerical ready project yet. I didnt set up any of the flash chip to upload specific names as and sd card, moreover I have yet to test the max voltages and funky handling to see if any sort of mishandling breaks the device, which will happen more likley than not during heavy gameing sessions on my bed or whatever

## Pictures 3d View
![alt text](imgs/3dview.png)
![alt text](imgs/back.png)  
![alt text](imgs/Schematic.png)
![alt text](imgs/pg1.png)
![alt text](imgs/pg2.png)
![alt text](imgs/pg3.png)
![alt text](imgs/purchase.png)
![alt text](imgs/purchasenewer.png)
![alt text](imgs/imagenewer.png)