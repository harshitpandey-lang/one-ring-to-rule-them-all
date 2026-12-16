---
title: "One ring to rule them all"
author: "Harshit Pandey"
description: "This is a tally counter ring which counts the number of rotation it made by itself.(it is made for meditation purpose.)"
created_at: "2026-11-05"
---

# NOV 5: Designed the Repo and selected the components

Spent the day figuring out the features I will need to make this ring. I figured out that I will need to make a ring that can soemhow counts the number of times I tap or rotate it-- the reason for this device is that in Tradational practice of meditation people chant holy names of god using a "mala" but in this world of tech we can use a ring that can help us meditate and also looks cool. 
### Purpose:-

>1. It is going to be used to store the number of rotation the ring will made and show it on the screen and it will be used to chant the holy names.

### Features:-

>1. It will count the number of rotations
>2. it has a display to show numbers
>3. it has a reset buttons
>4. it looks cool as it is made up of PCB
>5. it is made up two circular rings one of them will be static and the outer one will move that will have all the components
>6. the lower ring has a magnet that when will be crossed through the hall effect sensor will count as one rotation.

### Components used:-

>1. "DRV5032" - hall effect sensor
>2. "LR44 1.5V Micro Alkaline" - Coin Battery
>3. "ATTINY402-SSN-MICROCHIP-8 Bit MCU" - Microcontroller
>4. "0.42-inch I²C OLED module" - Display
>5. "Miniature tactile switch" - Switch
>6. Miniature permanent magnet
>7. Flexible PCB
>8. Miniature permanent magent

<img width="640" height="360" alt="image" src="https://github.com/user-attachments/assets/7de7d296-efed-4a5e-8e84-1f7a28289ca5" /><img width="320" height="317" alt="image" src="https://github.com/user-attachments/assets/19e8c1ea-5019-4515-a686-0e5941f642c0" /><img width="180" height="180" alt="image" src="https://github.com/user-attachments/assets/04f5da5a-d85d-48cd-b63f-2987df3927d0" /><img width="180" height="180" alt="image" src="https://github.com/user-attachments/assets/13542b79-926c-4bad-8e30-832581c6c3fc" />

https://lapse.hackclub.com/timelapse/KR8WRZVG9qCV


**Total time spent: 1h 29m**

# DEC 7 : finding the right components and ways to make the ring a reality

Realisation: I have realised that since its just a counter and to count i can just use a normal tactile sitch instead of the hall sensor. people can just click on the switch to count in and click on reset switch to get it reset.
Till today I was thinking of using the componenets i listed on the 5th novemeber. I have foud all the items etc on the amazon and robu.in website for the project. 
there are two ways i have foudn to make the rpoject:
1st is using small or miniature modules having BLE in them. but they are very big if i caomapre with what i want in size and takes a lot of energy to power them up.
2nd is to build a custom chip having ble and get it assembles and printed from china its adavatages are that it can be of very small size and it will have everyting nice and tidy. 
disadvantages of this methos is that it will be very expensive and finding the right compoenets and making the pcb design correctly si very hard. 

> i am trying all these methods and check which one i can work with.

<img width="1096" height="331" alt="image" src="https://github.com/user-attachments/assets/508d7dd8-1bac-4da7-abbe-10d70eb3ffc6" />

https://lapse.hackclub.com/timelapse/o2G33QNbOcRf
https://lapse.hackclub.com/timelapse/heQHBCuWRRr6

**Total tiume spent: 1h 46m**

# DEC 8: Finding the right set of methods and tools to build the counter.

I have been to the local market at Delhi India to find the nrf module whcih are of right size and can be directly used in my project what i have got is that finding an nrf module locally is difficult and the ble module having nrf chip and also the compact size is very expensive online . so I have bought a esp32-c3 supermini chip, the one given below .
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/dce18893-2c5d-4528-8d86-afc4e0f9550c" />

this on is also big my thought was to use this one to work for the ring but if i add tactile switch to it it will still be not so good to go it will be bulky for a ring to be and it can't be powered through the 3volt cell i have got . so i am thinking about making my own custom espc3 super mini with just my own required components only. i would avoid the wifi etc not needed. 

https://lapse.hackclub.com/timelapse/srVzT4tR6aoo
https://lapse.hackclub.com/timelapse/Zg9S0pk4irS6
https://lapse.hackclub.com/timelapse/i2PAy9gHNTBH
https://lapse.hackclub.com/timelapse/DqJsifA4_w3Z

started creating the design in kicad using the espc3 mini chip etc.

**Total time spent: 1h 23min**

# DEC 9: Completing the kicad design 

the kicad design was completed somehow with importing the two footprints that of the required components from the SnapEDA . then the design was complete with the checking wirrings etc completed .

here are the designs screenshots
<img width="433" height="241" alt="image" src="https://github.com/user-attachments/assets/99b43436-72ff-4689-8ed8-06a7d7301074" />
<img width="563" height="495" alt="image" src="https://github.com/user-attachments/assets/4655526f-29ef-47c9-8fd6-51fdbc252430" />
<img width="484" height="459" alt="image" src="https://github.com/user-attachments/assets/d8f04727-3549-4dcf-9d75-925af87899a8" />
<img width="165" height="125" alt="image" src="https://github.com/user-attachments/assets/af7762c6-9e2b-459e-9793-6d304c6fb8f7" />
<img width="345" height="310" alt="image" src="https://github.com/user-attachments/assets/4c098c48-9881-43d2-b856-53092ffc93fd" />
<img width="231" height="190" alt="image" src="https://github.com/user-attachments/assets/010e0f86-62f1-4cc2-9d61-0fc6cfdc4c1d" />
<img width="620" height="320" alt="image" src="https://github.com/user-attachments/assets/d17a84b6-0da9-4679-a883-3da1b586ad4a" />
<img width="378" height="526" alt="image" src="https://github.com/user-attachments/assets/3eb2fda1-c072-44e8-bfc4-f0fe1e87e064" />
<img width="352" height="383" alt="image" src="https://github.com/user-attachments/assets/1d215408-0604-49cf-8a23-545324a1f62b" />
<img width="530" height="580" alt="image" src="https://github.com/user-attachments/assets/e6da26e1-1872-4fed-8567-79db3bca5472" />
<img width="510" height="356" alt="image" src="https://github.com/user-attachments/assets/b3eca737-54a6-4dc7-b198-566d3ca8c2d5" />
<img width="530" height="342" alt="image" src="https://github.com/user-attachments/assets/2ca3b8d2-4d58-4ef8-8cb1-337fe5b61ea9" />


while asking for the reviews from the Hardware group over slack from HackClub i got to know that the power system of teh circuit will not work with the 3v cell i wam thinking of using . so they recommmenst using nrf chips instead of the esp32 -c3 chip here is teh recommendation

<img width="984" height="531" alt="{69228444-EB22-44FD-91F7-9A5C7E62FC81}" src="https://github.com/user-attachments/assets/5dc354c7-4c40-4944-a8f3-b321afbebc25" />

https://lapse.hackclub.com/timelapse/uXJqqshhlstA
https://lapse.hackclub.com/timelapse/spgVj6C2qiy0
https://lapse.hackclub.com/timelapse/d0rVrXdgTQvV
https://lapse.hackclub.com/timelapse/G9iIz9HDrF6w
https://lapse.hackclub.com/timelapse/gbbbJz3NIBmH

**Total time spent: 4h 26min**
# DEC 16 : testing the protype of kicad with espc3 super mini module if it will last long with 3v cell or not how much current it ca supply etc

Also documented the journal for the previous days. 
today withouting changing anything in the pcb schemetics and design i am doing the wirrings etc with the espc3 mini with 3volts cell and i will upload code etc to check if it will work or not in arduino ide and check it everything works with supermini or not. in the first time also when i decided to use the esp32 c3 supermini module i used the 3volt cell to check for how much time it can make the red light on the board glow and I was fascinated that it lasted more than 24 hrs or so . I know it is not a paarameter to check if the power system is good or not .
The wirrings etc is comleted . as you can see in this image .
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/29c5f72b-4665-482f-b517-d490e89bf450" />
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/6cef8700-567e-49f7-975e-02ff21d33347" />

https://lapse.hackclub.com/timelapse/JqcyjRV8Zzxi
https://lapse.hackclub.com/timelapse/G9iIz9HDrF6w
https://lapse.hackclub.com/timelapse/spgVj6C2qiy0

** Total time spent: **
