


Total time 51.8167 hours
 51 hours 49 minutes across 15 entries.
Ai Gen^
---

## 10-26-20
*(Logged: 10/27/2026)*
_Time spent: 1.1166666666666667h_
I'm finally done with this project I finished wiring the missing thing, this was the 5v lines sd power cards and anthing else that i missed orginally. Just did this the other day and this is it so all I have to do is  submit 

![alt text](imgs/last.png)
[lapse](https://lapse.hackclub.com/timelapse/18y-H-Yuuu93)


# 7/19/2026 8 PM -Switching away from pd sink for through cc lines
_Time spent: 0.9h_
Now im deciding to replace the pd sink with through line cc. So instead of requesting power from pd sink, it just puts it through so its a direct wire. Im having trouble of setting it up 
![alt text](imgs/image7.png)
https://lapse.hackclub.com/timelapse/rv2W2OZHfICc


# 7/14/2026 8 PM -Almost done
_Time spent: 1.833333h_
Ive got the locations set up perfectly, now i just need to fix what i broke previously
![alt text](imgs/image6.png)
https://lapse.hackclub.com/timelapse/7IRRsocVGyIh



# 7/12/2026 8 PM -Replacing items
_Time spent: 3.783333h_
Orignally all project design was done on the web version, after switching over there were some issues this mostly revolve around the fact some componets were some how multiplayer despite being smd componets grrr anyways I have to manualy replace each and everyone so it looks norm
![alt text](imgs/image5.png)
https://lapse.hackclub.com/timelapse/lPh6zpLOUdXc




# 7/12/2026 8 PM -strobing light set up
_Time spent: 1.716667h_
I'm still looking around for replacemnet parts for my power supply chip. I will see what happens in the future. Also wanted a strobing light for cool vfx ig
![alt text](imgs/image4.png)
https://lapse.hackclub.com/timelapse/tCcBPlLCGL9s



# 7/11/2026 8 PM -Nothing Important done
_Time spent: 0.916667h_
I havent done anything too much important, just looking at max voltages thinking about switching chips for better use case scenarios
![alt text](imgs/image3.png)
https://lapse.hackclub.com/timelapse/R2Kr1fblvWoV





# 7/10/2026 8 PM - Part Alteration, Switching to pd less system
_Time spent: 1.783333h_
I wanted to remove the pd system, this was becuase there are two ways voltages can come inside so thats what im attempting
![alt text](imgs/2image.png)
https://lapse.hackclub.com/timelapse/-HiVunKwBV1b



# 7/8/2026 8 PM - Reset to 4 layers instead of 2
_Time spent: 1.383333h_
I wanted to change it to a 4 layer i think
![alt text](imgs/image.png)
https://lapse.hackclub.com/timelapse/wcpQ1jDAmWnQ

# 6/30/2026 8 PM - PCB SETUP
_Time spent: 11.683333h_
This was a while ago idk what happened
![alt text](imgs/1image.png)
https://lapse.hackclub.com/timelapse/1LT6G1EHFU1c


# 6/30/2026 8 PM - Pins on main hub

_Time spent: 3.816666666666666h_

![image](https://stasis.hackclub-assets.com/images/1782852167709-9s8eo3.png)


I placed a bunch of capactors as decoupling capacitors near av and dv lines 

place a crystal as well which was the right frequencey

and had set up the reset pin property which was listed there
I dont want to get into to much depth on what i did i need to finish this project today
oh also a resistor on pgang from 3.3 v as so its perma set that way

![image](https://stasis.hackclub-assets.com/images/1782852167709-9s8eo3.png)

# 6/25/2026 5 PM - dual voltage setup

_Time spent: 4.316666666666666h_

![image](https://stasis.hackclub-assets.com/images/1782405376799-kdzpov.png)

Turns out I used the wrong MOSFET. If I applied 15V to the gate, I would have burned it up.

I had to switch up my og schmematic to get it working researching for one that was also smd pmo.

I added another MOSFET as well

![image](https://stasis.hackclub-assets.com/images/1782405456179-somg7a.png)

This works so whenever I connect the VBUS to the source part, the voltage only runs whenever there is no voltage that is greater than 5V from HVCC

Keep in mind, HVCC is the port from the female usb c, so when the charging cable is connected, it should be giving either 5V originally or 15V, either way that is equal to or greater than the source voltage (5v), and with that, it will stop the voltage of 5v from vbus male(ie the steamdeck/laptop). And with that in mind I now had to drop 15v from the charger to 5v for the laptop.

![image](https://stasis.hackclub-assets.com/images/1782405916784-vmstsx.png)
This is a step down converter. How this works is that it take the 15 v from mosfet 1 and steps it down to a safe 5.29V but why have I done this instead of 5v, well its cuz the Schottky diode drops the voltage in return for preventing voltage from going the other way. kinda like a binding vow. It sucks i have to do this but anything for circuit protection. 


![image](https://stasis.hackclub-assets.com/images/1782406088787-b0d6dr.png)
 I also placed some capactors near the usb3.0 pin 

![image](https://stasis.hackclub-assets.com/images/1782406125236-yxip11.png)
just in case yk as decoupling capactors


Just a step back on how voltage does on this multiple sichs can happen

a)I plug in my hub, then my charger. Originally, this would cause Source and drain to be connected but if a charger is connected it would cause 5v to go into the mosfet gate, causing a 0 difference between 5v(source) and 5v (gate). This jump in voltgage from 0  to 5v in gate would shut off this source to drain line. Eventually after the pd sink has bargained for 15v it would cause it to let some voltage through as the line would switch from 5v to 0v and 15v. whatever the case it should be fine.

B) I plug in my hub and remove my charger. When this happens, the hvcc to 15V MOSFET switches off, thus in turn causes the 15v to 5v converter to switch off. This means the VBUS female is 0v. This means that voltage can flow from source to drain, the drain being 5v line. In order to prevent backflow voltage and damage the buck converter there is the shottkey diode. 
I think it only works like that so it should be good

![image](https://stasis.hackclub-assets.com/images/1782405376799-kdzpov.png)
![image](https://stasis.hackclub-assets.com/images/1782405456179-somg7a.png)
![image](https://stasis.hackclub-assets.com/images/1782405916784-vmstsx.png)
![image](https://stasis.hackclub-assets.com/images/1782406088787-b0d6dr.png)
![image](https://stasis.hackclub-assets.com/images/1782406125236-yxip11.png)

# 6/21/2026 12 AM - Sink PD

_Time spent: 2.3h_

Finally wired up the sink PD chip. I'm still super confused about it, but I tried looking online. For some reason, the schematics show diodes, but no info about them. The same goes for resistors, it has it on the schematic but rarley even talks about it 



![image](https://stasis.hackclub-assets.com/images/1781922708479-wehrf7.png)

two cc lines to barter for power 
    

![image](https://stasis.hackclub-assets.com/images/1781925067529-jtwhkw.png)
en hvdcp is about enabling a type of pin. Connecting to ground with a 900k resistor helps it enable BC1.2 detection

and after looking at my notes turns out i shiould just leave it hanging. BC1.2 is about usb charging and hvdcp is about some random version made by the company. I dont need it to go specifcally anyway. Ill just leave it hanging 
![image](https://stasis.hackclub-assets.com/images/1781979177912-mgd7id.png)

![image](https://stasis.hackclub-assets.com/images/1781979183646-ychi4h.png)
also that en_n pin is connected to ground since 

"When EN_N is low, the whole system is enabled."


![image](https://stasis.hackclub-assets.com/images/1781979535426-ipcih1.png)


arrr is meant to be floating for gpio mode, this is done via resistors. I have those already tied in from a while ago 

![image](https://stasis.hackclub-assets.com/images/1781979670826-wz4jxx.png)
im planning on using a voltage probe on fault/out, which will help me debug stuff.
![image](https://stasis.hackclub-assets.com/images/1781980107412-yww21p.png)

and now I realize that is does absolutely nothing and im removing it


I think i explained it all now and im too lazy to explain the rest 
![image](https://stasis.hackclub-assets.com/images/1782001126641-7ty1i1.png)

![image](https://stasis.hackclub-assets.com/images/1781922708479-wehrf7.png)
![image](https://stasis.hackclub-assets.com/images/1781925067529-jtwhkw.png)
![image](https://stasis.hackclub-assets.com/images/1781979177912-mgd7id.png)
![image](https://stasis.hackclub-assets.com/images/1781979183646-ychi4h.png)
![image](https://stasis.hackclub-assets.com/images/1781979535426-ipcih1.png)
![image](https://stasis.hackclub-assets.com/images/1781979670826-wz4jxx.png)
![image](https://stasis.hackclub-assets.com/images/1781980107412-yww21p.png)
![image](https://stasis.hackclub-assets.com/images/1782001126641-7ty1i1.png)

# 6/17/2026 3 AM - Slight work on hub and pd sink

_Time spent: 6.466666666666667h_

I worked on the hub part 

This is the gensley GL3523-OTY3C
there is a datasheet but like my last journal, its not written too well

The r term was easy enought luckily, I just had to connect it to a 20k ohm resistor as said on the datasheet


![image](https://stasis.hackclub-assets.com/images/1781481207634-r8syw8.png)


P0 seems to represent the upsteam channel for this port 

so anyways i started routing everything. 

![image](https://stasis.hackclub-assets.com/images/1781664175363-6mt8d7.png)
usdp represent upsteam
sddp represents the GL3223 chip to send data from the 2 sd card
usbdp represents the usb port which i switched out to a usb3.0 port cuz why not, may as well as attempt for the fastest data transmision


![image](https://stasis.hackclub-assets.com/images/1781664347749-uubjvm.png)

ep represens the bottom pad so i just connected that to ground nice

this is the male usb c port. this part will connect to the Steam Deck. 

![image](https://stasis.hackclub-assets.com/images/1781664429656-yesete.png)


I still havent set up the cc1 cables so that will be my next task.

The reason is im having trouble with the cc is because i want to have somehow transmit cc voltage requiremnet from the female charger port but I dont know how to do that as such im having a lot of trouble. 


![image](https://stasis.hackclub-assets.com/images/1781664693526-b6dldk.png)


As spoken previously i have replace the usb port with a 3.0 version for faster data transmission. I most likly wont need this in the long term but yeah. 

lastly Ive started to work on the power sink. Theres been a couple of issues to say the least. 

I want to be able to transfer data from the usb c female port but i dont know how to get it working without screwing it up. I don't know how to get the proper voltage to be sent from one way or the other when its either charging or transmitting data. So ive been having a dilema wheter i should give up or no in terms of data transfer. also these tx2 cables were giving me trouble but i decided to leave it handing. 

![image](https://stasis.hackclub-assets.com/images/1781664938932-52vvns.png)
lastly much hasnt been done in the power sink yet


Temporarily, I have decided that this to only works with SteamDecks and laptops that charge on 45 watts of power. So sorry, iPhone, luckily it can still send data to the iphone with the sd card so it isnt that much of an issue. 

I connected the snk isent and snk vset pins to a bunch of resistors that is meant for it 
![image](https://stasis.hackclub-assets.com/images/1781665511682-dx3xx5.png)


I also connected the cc cables from the female usb c  connetroe but it is subject to change 
![image](https://stasis.hackclub-assets.com/images/1781665559258-q7kpoq.png)


Anyway, all 3 schematics 


![Hub+male](https://stasis.hackclub-assets.com/images/1781665587215-4ib0dy.png)

![DataLines](https://stasis.hackclub-assets.com/images/1781665599192-ry0wv9.png)

![PowerDelivery](https://stasis.hackclub-assets.com/images/1781665608861-q8q7e2.png)

![image](https://stasis.hackclub-assets.com/images/1781481207634-r8syw8.png)
![image](https://stasis.hackclub-assets.com/images/1781664175363-6mt8d7.png)
![image](https://stasis.hackclub-assets.com/images/1781664347749-uubjvm.png)
![image](https://stasis.hackclub-assets.com/images/1781664429656-yesete.png)
![image](https://stasis.hackclub-assets.com/images/1781664693526-b6dldk.png)
![image](https://stasis.hackclub-assets.com/images/1781664938932-52vvns.png)
![image](https://stasis.hackclub-assets.com/images/1781665511682-dx3xx5.png)
![image](https://stasis.hackclub-assets.com/images/1781665559258-q7kpoq.png)
![image](https://stasis.hackclub-assets.com/images/1781665587215-4ib0dy.png)
![image](https://stasis.hackclub-assets.com/images/1781665599192-ry0wv9.png)
![image](https://stasis.hackclub-assets.com/images/1781665608861-q8q7e2.png)

# 6/13/2026 5 PM - DATA lines

_Time spent: 6.55h_

I worked on the entire data SD section. TBH, this was absolutely terrible. There was no example diagram/schematic given by the chip manufacturers, and I had to copy and paste what other people did with this chip. Some people didnt know what they were doing just placed capacitors and resistors willy nilly. Honest to God, I wanted to hurl my keyboard at the wall; it was pissing me off that much. I wish I could give myself 12 hours, since the amount of BS researching I was doing actually gave me a headache

Let me tell you where it all went wrong 


![Schematic_RELIC_2026-06-13 (1)](https://stasis.hackclub-assets.com/images/1781367912687-kvgbdk.png)

Originally, each pin signifies 2 things, but this is not clearly signified on the datasheet; it has to be "implied" how it works is that it is a money-saving tactic, and essentially, they both do the same thing

![image](https://stasis.hackclub-assets.com/images/1781368181687-wx7hom.png)

That's good and all, but it wasn't written anywhere. I thought that it was meant for the microSD version, which makes no sense either, since microSD and regular SD are the same thing, except microSD is missing write protection. Turns out it's meant for this BS Sony adapter, which god knows who uses in this day and age. I wasted a good chunk and sicne the manufacturer doesn't write anything down, I wouldn't know.

The next issue was the spi flash thing. after a little resarch i reliaze that I don't need that flash, it's just meant if I want to customize it, and to be honest, I don't really care for the name as I plug it into the machine and it works but for some reason everybody i check is using an spi module bruh. 


![image](https://stasis.hackclub-assets.com/images/1781369119729-m4b0q2.png)

Individual pins also gave me a hard time luckily the r term came in clutch. It said 680 ohm and 1 percent variability. Boom got it and connected to ground. For some reason, the people who used this chip before didn't use that type of resistor, but rather 1k ohm resistro. Just say you didn't read the datasheet bro. I did something similar to the led pin. I wasnt sure what resistor to put for the led so I just copied someone else. Worst-case scenario, I blow up the resistor and led.

![image](https://stasis.hackclub-assets.com/images/1781369579897-aet5dn.png)

Anyway, the x1 and x2 pins gave me a hard time. These two pins are supposed to connect to the external crystal. GPT said its not really necessary, but heat can often cause the polarization or wavelength of the onboard chip to screw up, and since I'm connecting it to the Steam Deck, the hot air blowing on it could cause some issues. I've decided to add the crystals and some reference schematics also decided to do so as well. I had to place a couple of capacitors from one side of the crystal to ground. I'm not sure why, but I'll do it. 
![image](https://stasis.hackclub-assets.com/images/1781369959067-b3zdnz.png)

The VUSH pins also gave me a lot of trouble. The schematic says nothing remotely helpful 
![image](https://stasis.hackclub-assets.com/images/1781370175417-jvssfh.png)
So I had to do a bit of research. Turns out I just connect it to the power pin for the SD card and a coupling capacitor near ground. It wasn't that bad, but I didn't know what to put and do since the datasheet is so incredibly vague. 
![image](https://stasis.hackclub-assets.com/images/1781370314518-ug2evf.png)
Oh, and right next to it is the write-protect chip. Since it isn't used on a micro SD card, it gets grounded

Lastly, the av dv 1.3 3.3 lines. I had no need for it, but I NEED to add a bunch of decoupling capacitors, i dont know why, but if I have to. There's 1 small capacitor as a high-frequency filter it helps for the digital switching, and 1 chonker as a bulk decoupling capacitor smooth out larger, lower-frequency voltage fluctuations or power sags on the 3.3V rail when the chip or SD card initializes or starts a heavy read/write cycle. 
![image](https://stasis.hackclub-assets.com/images/1781371280906-35yrr9.png)

![image](https://stasis.hackclub-assets.com/images/1781367912687-kvgbdk.png)
![image](https://stasis.hackclub-assets.com/images/1781368181687-wx7hom.png)
![image](https://stasis.hackclub-assets.com/images/1781369119729-m4b0q2.png)
![image](https://stasis.hackclub-assets.com/images/1781369579897-aet5dn.png)
![image](https://stasis.hackclub-assets.com/images/1781369959067-b3zdnz.png)
![image](https://stasis.hackclub-assets.com/images/1781370175417-jvssfh.png)
![image](https://stasis.hackclub-assets.com/images/1781370314518-ug2evf.png)
![image](https://stasis.hackclub-assets.com/images/1781371280906-35yrr9.png)

# 6/9/2026 2 AM - Researching parts

_Time spent: 3.25h_

Ok, so I've been working a lot and researching. I've come to multiple conclusions currently 

a) There should be 3 parts in this project
    
1. The hub controller
- This is where it will control it all 
- Gl2523 is my current contender; however, CH335 is also a runner-up since that chip doesn't require any sort of EEPROM flashing, or so I'm told. More research will tell
- I'm not too sure what else this will do other than handle the USB-A and SD card system in tandem 
-It currently will not handle both SD cards together, and that will be the job of another chip that I will type down the line.
- In the schematic, I've also added the male usb c connector that will be used to connect the deck to the hub. I have a sneaking suspicion that I will be required to add some sort of resistors for it, but not completely sure. 
-

![image](https://stasis.hackclub-assets.com/images/1780890770167-1pxk9q.png)


2. The power delivery system
    
- I have currently chosen the HUSB238. It's fully compatible with Type-C and its capable of 100 W of power, nice
- as said prev, I don't want to set this up by any sort of code flashing, so all voltage regulation will be set up by adding resistors to it. Will calculate later using the assigned docs
- The current idea is that it will power the Steam Deck when the additional charger is connected, and when it's not, the SD and USB hub will pull power from 5V lines 
- Also, I will need to get a step-down voltage reducer from 15 v from the Steam Deck to 5V when connected to outside power. 
- This should, in theory, help with power negotiation. I'll see what happens as I go down the line 
- 
![image](https://stasis.hackclub-assets.com/images/1780928344841-3abj5n.png)


3. SD to USB card data transfer stuff

1. there is 3 things for data transfer: a USB port for flash drives, a micro sc card, and a regular SD card port. I don't know why I'm doing 3 different things, but I want to let people who don't want to pay extra for an SD card be allowed to use SD cards that are lying around. Also, I want to have higher speeds, as some SD cards have an extra row on the bottom (for photography), so they can choose that for extra fast load times. I haven't thought out how that will work so right now I just have the normal version as the slot.
2. 
![image](https://stasis.hackclub-assets.com/images/1780928307732-mboz2u.png)

![image](https://stasis.hackclub-assets.com/images/1780890770167-1pxk9q.png)
![image](https://stasis.hackclub-assets.com/images/1780928344841-3abj5n.png)
![image](https://stasis.hackclub-assets.com/images/1780928307732-mboz2u.png)
