---
Title: "Smart Irrigation System"
Author: "Benedikt 314159" 
Description: "A monitoring and control unit of a smart irrigation system with soil moisture sensors, environmental sensors, display, buttons and SD logging."
Created On: "13/04/2026"
Total hours: ~ 175h (my mum says thier actually *much more*...)
---

# Journal

## April 13, 2026

I looked for possible solutions for my idea of a smart irrigation system and searched for existing repositories. However, nothing really fitted my needs, so I decided to build my own system.

I researched the required hardware and learned how capacitive soil moisture sensors work. I also started thinking about how the system could monitor several plants individually and how the data could later be used for automatic watering.

Time spent: 5 h

![Test](images/Progress/First_Test.jpg)

\---

## April 20, 2026

I ordered my first soil moisture sensors and tried to monitor soil moisture with an ESP32 DevKitC. I had some issues when using Wi-Fi and analog readings at the same time on the ESP32. I had to figure out which analog pins were still available while Wi-Fi was enabled and which six pins I could use for the sensors.

I coded the first basic working version of the system and designed a simple but good-looking web interface. For that, I had to revise my HTML skills, which were not very strong at that point. I also had to decide which file format I wanted to use for the database. I chose `.csv` because it is much more lightweight than SQL or JSON databases. I had also worked with `.csv` files before, so it was easier for me to get started and modify them using C++ on the ESP32.

I could not find a good existing library or code example that fitted my use case, so I had to code the CSV logging functionality from scratch.

![firstBreadBoard](images/Progress/20260413_204009.jpg)
![firstBreadBoard](images/Progress/20260416_212346.jpg)
↑ Images of the first conceptional breadboard setup

![firstData](images/Progress/20260419_100718.jpg)
↑ this was the first data set I catured with the sensors and is captured as a `.csv` file

![firstCode](images/Progress/ScreenshotCode.png)
↑ Screenshot of the code. Look at full code [here](images/Progress/main_cpp_old.pdf)

![firstWebInterface](images/Progress/ScreenshotWebInterface.png)
↑ first WebInteface (already working!!!)

Time spent: 8 h

\---

## 1 May, 2026

I decided to add a display as an addition to the web interface and ordered a 2.4" TFT LCD screen with resistive touch. However, the display I ordered was especially designed for an Arduino Uno R3 or compatible boards.

Because of that, I had to decide whether I should order a different display, connect the display directly to the ESP32 with wires and lose many of its GPIOs, or connect the Arduino to the ESP32 using some kind of communication protocol.

I researched different kinds of buses and the capabilities of the built-in chip of the Arduino Uno. I came to the conclusion that no bus would be really suitable for transferring a decent amount of display data reliably and fast enough with the Arduino Uno. The Arduino processor would also be too weak for processing diagrams smoothly. Therefore, the diagrams would have to be processed on the ESP32 before being transferred, which would make the system unnecessarily complicated.

In the end, I decided to wire the display directly to the ESP32 and accept the reduced number of free GPIOs.

![DisplayTest](images/Progress/20260612_181839.jpg)
↑ First Image on Display. There were still errors like you can see :(

Time spent: 6 h
This included trial and error, research and consideration of different possible solutions.

\---

## June 12, 2026

*20.05., 28.05., 05.06., 12.06. and dates between*

At this point, I first had to clearly define the goals of the project because I kept getting more and more ideas. I considered adding a battery, a USB-C connection, many different sensors, a small solar panel and several other useful or less useful ideas.

To organize the project, I drew a concept diagram and wrote down which GPIO pin should be used for which device. This took longer than expected because some ESP32 pins were not actually capable of doing what I wanted to use them for. There was also still a lack of analog input pins, so I found an I2C analog input expander and ordered it for breadboard testing.

Besides the breadboard prototype, I wanted to build the system as a solid PCB. I researched different PCB design programs and chose KiCad as my preferred PCB design software. I had to get used to the basic principles of PCB design, the general PCB design workflow and some unusual traits of KiCad.

This also took much longer than I had expected. By the end of May 2026, I started designing the PCB for the project. During the PCB design process, I realized that the proportions I had imagined did not really fit reality. Because of that, I decided to split the PCB of the main unit into separate PCBs that could be stacked on top of each other.

At first, I designed the boards as 4-layer PCBs because that made routing much easier than on a 2-layer PCB and I did not have to worry as much about component orientation and trace routing. Later, I changed the design to a 2-layer PCB because it is much cheaper to manufacture.

In addition, I decided to use JLCPCB for PCB manufacturing and researched suitable components. This was quite complex for me because I had not worked much with the specific features of PCB components before. Until then, I had mostly used breadboard modules, through-hole resistors, capacitors, diodes and single-wire- or analog-sensors.

By the end of May, I had created the first PCB design. However, I realized that manufacturing both boards would be much too expensive, around 250 €, so I decided to focus more on the code for a while and postpone the hardware order.

This whole process of getting used to PCB design software, making first attempts, failing, fixing problems and finally achieving some progress took a long time. I did not track the time exactly, but it must have taken much more than 20 hours.

![KicadSetup](images/Progress/20260520_182432.jpg)
↑ My KiCAD designing setup :)

![PCBSetup](images/Progress/20260520_210820.jpg)
↑ First time switching to PCB workbench with this project in KiCAD

Time spent: 20 h

\---

## June 15, 2026

After the disappointment with the first PCB design, I focused more on the code for the project. I mounted the modules on a breadboard and tested the wiring of the components. During testing, I found some errors in my wiring configuration. I fixed these issues and tested almost every part of the board.

The display was still much more complicated than the other parts. I also had to revise different bus types in order to understand the communication of the 8-bit display, the I2C sensors and the SPI SD shield.

In addition, I ran into some issues with the analog button wiring, so I had to test different kinds of pull-up resistors until it finally worked.

I modified the schematic of the PCB according to these changes and also completely redesigned the PCB layout as a two-layer board (I actually had to do it twice because I forgot to save my changes). This should save about 100 € in manufacturing costs compared to the previous design.

![breadboard](images/Progress/20260605_221754.jpg)
↑ The breadboard looked like this from that on

![KiCAD](images/Progress/20260528_220145.jpg)
↑ Another photo of me editing something in KiCAD

Time spent: 12 h

---

## June 30, 2026

I worked on the screensaver feature. For this, I downloaded a short TikTok video as an `.mp4` file and converted it into a `.gif` file using an online converter. I was then able to process this file with a desktop program and convert it into an `.mjpeg` file, which could be read by the ESP32.

I had to do a lot of research to find a suitable system for decoding and playing a video from an SD card on the ESP32. After several tests and adjustments, the lizard video now looks amazing and is exactly what I was looking for. Additionally, everything is already prepared for implementing screensaver interrupts later.

[LizardVideo](images/Progress/20260630_183828.mp4)
↑ I got it!
![LizardFoto](images/Progress/Lizard.jpeg)

Time spent: 5 h

## July 1, 2026

After asking in the Hack Club hardware channel, I learned that I can submit both PCBs because they belong to the same project. I reorganized the repository by moving the PlatformIO firmware into `/firmware` and creating a separate `/pcb` folder for the KiCad files and Gerber exports. I also added some features and improved the PCB to the final design. Now everything shold be working fine...

Time spent: 6 h

![ProgrammingSession](images/Progress/20260803_193211.jpg)

## July 6, 2026

I prepared the mechanical files for the final submission. I exported both
PCBs individually as STEP files and imported them into FreeCAD.

I then created an assembly of both stacked PCBs to verify their relative
position and exported the complete assembly as a STEP file. I also updated
the JLCPCB cart and cleaned up temporary KiCad log files.

Time spent: 5 h

![stacked boards](images/Progress/stackedBoards.png)

## July 15, 2026

I ordered the PCB from JLCPCB and came to some issues with a footprint of the USB CP2102 Chip.  Because I was on travel with school I replaced this part in my order on 16.07.2026.

This was my final cart for the order:
![cart](images/Progress/cart.png)

Final BOM:
![BOM](images/Progress/bom.png)

Time spent: 1h

## July 23, 2026

I received an Emails about a mismatching of the audio jack. With some friendly email communication I could solve those Issues and received the boards at July 24. But I were on vacation so I could only inspect the boards when I came back at July 27.

Time spent: 1h

![Emails](images/Progress/Emails.png)

## July 27, 2026

I unboxed the pcbs and checkt rought dimensions of the existing parts. I realised that many of the parts I would later assemble doesn't match the dimensions of the board. Therefore I had to think of some solutions for those but I was really disappointed. Eventhough I was too tired to proceed with soldering.
![boards](images/Progress/package.jpg)
![boards](images/Progress/boards.jpg)

Time spent: 2h

## July 28, 2026

I tested the boards and as soon I as I drawed some current at some parts the cp2102 chip got hot and destroied itself. I first thought of a short circuit due to mismatching package types. Therefore I had to spend the whole day with replacing the chip and wiring the USB-c to the microusb directly.  That didn't work. I also tried to wire it to the exposed pads of the removed cp2102 but that also didn't work. I have been really disappointed.

![Problem](images/Progress/20260803_174404.jpg)

Time spend: 8h

## July 29, 2026

I proceed with yesterdays strategie but I had to start over with a new board I realiesed that the short circuit only appered when I had soldered the MQ2 Sensor to the board. therefore I looked into the schematic again an noticed that all current has to float through the cp2102 chip. I had the solution that I wired a parallel wire to the dcdc converter of the esp32devkit c directly to split the current and prevent it of floating through only one thin wire. That suprisingly worked fantastic! Even the display turned on and every status LED lighted up as intended. Now I only have to test the data transphere...

![coding](images/Progress/20260416_212341.jpg)

![board](images/Progress/boardlightup.jpg)
![board](images/Progress/boardlightup2.jpg)

This struggle took very long. Time spent: 5h

edit: no success while coding. SD mount failed, USB communication doesn't work. I actually don't want to proceed. Time wasted here: at least 3h

Time spent: 8h

## July 31, 2026

I fixed SD failures. I succeed by showing up the lizard video on the screen. I am not able to use the USB-C. I forgot to cross the UART cables and end up wiring those manually to the Devkit C. Eventhough the communication didn't worked. I also soldered the buttons directly to the board and tested them. They worked perfect and also the MQ2 Gas sensor worked without any bigger issues.
I also tested the battery and the boost converter they worked perfect :) Next step is to test the I2C communication and to find out if or how to find around the usb connection issues.

![board](images/Progress/First_mislucked_board.jpg)

Time spend: 6h

## August 1, 2026

I laied the hardware issues to the side and started coding. I coded a selfcheck class that automatically initializes the components of the board. I had to do some debugging but on August 2 the first part of my code all worked fine!
Time spend: 4h

![code](images/Progress/ScreenshotCode.png)

## August 2, 2026

I tried to use functilns of board 2 but after quite a bit of software bugs and some new functions nobody ever asked for I found out that the wire to board 2 were broken and the board wasn't even supplied by power.
I soldered new connectors to the board and reached the state of August 1. But I also did some research on GUI engines.
Time spend: 2h

![working](images/Progress/IMG-20260620-WA0004.jpeg)

## August 3, 2026

My goal for today was to get the LEDs working properly And to address the ADCs. But before I could start I had to realise that again some connectors didn't properly connect. So again soldering of wires that don't want to stick in the holes they're supposed to.
Finally everything was connected I asked AI to find software bugs. My self check class couldn't have worked or thrown an error because the begin functions don't throw an error but return non-zero values so I had to modify the complete class. In the end it worked so it thrower errors. But I didn't want to get those errors. It started with simple Errors that the ADCs and the clock couldn't be addressed or called by their begin functions. I tried a lot but that didn't worked. I got even more cable broken at their connectors, my Laptop was constantly throwing errors because the connected device was pulling too much power from the USB port because I probably miswired the MQ2 so it heated up to more than 60°C... Anyway I had a successful I2C scan. but as I wanted to repeat it it didn't work. I thought it would have been a software bug but it turned out to be another hardware problem.
It took me hours until I decided to turn all over. Until then I had already tried to throw away all files aren't necessary needed.
But then I started wir a new board. I learned from my mistakes with board 1 and 2 and tried to connect everything using connectors then can easily be removed. Finally after I had soldered alle components except for the buttons and the MQ2 I could successfully use the I2C of the ESP32 Devkit c. It took me again a lot of time until I reached the state of August 1. Eventough the LEDs still don't light up and the SD card doesn't work I had wasted around 8.5 hours of my life here and still don't really know what the error was. It was one of my least successful and enjoyable days this year. I think it was the last bigger project in my life.

Time spend: 9h

![Struggle](images/Progress/20260803_125140.jpg)

## September 15, 2026

I tested the pcb functions and found some errors. I fixed them by wiring some cabels and got every system working. But due to lose contacts some features didn't work all the time. Some  contacts shortened 3.3V and 5V so sometimes features like the sd card didn't work because of a mismatching voltage.  The RX and TX wires were accidently not crossed so some more wires were need to make the USB communication via Board-USB2UART bridge possible.

Time spend: 10h

![Board](images/Progress/TestCP2102N.jpg)

## October 15, 2026

The lose connections and the annoying wires sucked so I decided to focus on the next iteration of pcb. I decided to put everything on one single pcb. Moreover I tried to get rid of the modules and use an ESP32 directly soldered to the board. Besides, I wanted to have a  larger display and looked at adafruit for larger seperate displays.

First I started to unify the pcbs  by just adding each ones components to a new KiCAD project folder. I realized that some components I chose weren't optimal or mismatched my requirements. In addition, I realized that all the components were too big for the small pcb.

![image](images/Progress/commit.png)

Time spent: 5h

## October 16, 2026

![image](images/Progress/20261021_092406.jpg)

I started all over from scretch. I did further research on the circuits and components, watched Youtube Videos and found new tools like the buckboost converter calculater from Texas Instruments. I read articles about the functions of  capacitors, I read datasheets and decided for components which are well documentated. With that knowledge and the experience I gained while developing the first iteration of the project I started all over with a blank KiCAD Project.  The iterating progress can be seen in the commit tree.
The carts can be seen in the project root.
The additional displays are for spare options if Version 2 still doesnt work so I can just use them instead of building a whole new pcb.
![cart](cart_adafruit.png)
![cart](cart_jlcpcb.png)
Together pcbs and display hardware will cost around 560$

Time spent: 20h

## October 29, 2026

I tried to reduce the cost by placing all components to one side of the board. This should decrease the cost of the board by about 40$. Therfore I had to generate a slot into the pcb and put the fpc on the top wide of the board. In addition to that, I realized after 3D printing a 1:1 Model of the board that the USB connector has to be placed much closer do the board edge in order to be usable.

Time spent: 2h.

![image](images/Progress/board01.jpeg)

## Novebmer 4, 2026

I tried to reduce the cost even further by trying to switch to pcba economic. In order to achieve that I realized, that the board size was to small for Economic PCBA. I added a breakoutpart to enlarge the surface. I wanted to use this space instead of wasting it so I designed an I2C expander and some example footprints to use it as a pcb ruler like one I saw on adafruit. I planned how to add the features I planned like the fan, the LED Stip and some other pwm depending features. I tried to find a I2C GPIO expander and even found some on Texas instruments but those were eigther far too expensive, didn't match the PWM frequencies I needed, or weren't in stock at JLCPCB. The best possible Solution I found was putting an STM32 microcontroller beside and let it communicate with the ESP32 via I2C protocol. But the STM32 microcontroller would have to be programmed and so I would need addiditonal tools or I would have need to have another accessible Serial interface and on top of that I would have to programm all neccessary features to this STM32 and all commands. That would increase the risk that in the end nothing would work so I thought of switching the display interface type from the 8-bit parallel interface to an SPI interface because this would save many GPIOs wich are also capable of doing PWM with the wished frequency.  I also considered wheather to expand the pins I used for the 8bit parallel bus to a GPIO expander but this wouldn't be fast enought and more complex while programming and configuring.

![sdcart](images/Progress/sdcard.png)

Time spent:  5h

## November 12, 2026

I put forward my plans to switch the Display interface type to SPI. I started with the pinout of the connector from the datasheet and reworked everything until the concept for the SPI worked. I deleted the 8it voltage stabalizer chip I used prevously. Moreover I had to delete many wires in the layout . I placed many symbols in the schematic. Looked after many components' datasheets and pinouts. I downloaded footprints, installed tools like easyeda2kicad, made a new library directory on my desktop. all together I spent about 6 hours doing that.

![search](images/Progress/12.11.png)
the actual history is much longer but doesn't fit on this screenshot.

Time spent: 6h

## November 13, 2026

I looked after my switch decisions. I previously decided for 4 simple push buttons as my switches but while researching I found much nicer keyboard switches on adafruit. I decided to switch the switches (funny sentence probably nobody will ever value). There was too less space for putting 4 buttons there so I deleted one (I don't neccessary need the Lizard screensaver button). I downloaded new footprints, placed them rearranged other parts to fit the board. I also decided for a silent Nocuta fan like Used those used in my 3D printer but I wasn't sure wheater to stay at a diameter o 40mm. Maybe i want to switch to 60mm.

![nocuta](images/Progress/Nocuta.png)

Time spent: 2h

## November 14, 2026

I realized I didn't used the space on the pcb properly an I could also better split the different regions on my pcb. I deleted alsmost everything and completely started over with placing components. B ythat I had much cleaner areas where to put noisy pards like the buckboost converter away from the analog woltage regions and where to put my fast signals and display stuff. I also menaged to get nearly symmetrical places for the audio jacks and put the peripheal interfaces all on one side of the board. by doing that I got so much more space on the board that I decided to put a sound buzzer onto the board. It might be usefull. So if there is any kind of crazy error I could not only get visual but also auditive feedback like the Plants are in fact screaming because the tank is empty an their soil is completely dry :) . I decided for an 60mm 5V Nocuta fan and located the holes in the PCB.

Furthermore I generated the gerberfiles and configured the part at JLCPCB.
 ![3dprint](images/Progress/20261115_165532.jpg)

Time spent: 7 hours

## November 15, 2026

I finished last things I wanted to do before merge and before requesting submission from HackClub. I checked the gerbers and the PCB files of this project wit AI and it found some Issues with a MOSFET placed in the wrong direction it criticized my retundant buck converter. So I fixed it and deleted this unneccessary piece of hardware. I also fixed some other smaller Issues, like added a Mosfet to the buzzer so not the whole current flows through the GPIOs of the ESP32. I also added some Adafruit WS2812 LEDs and first wanted them to be assembled by JLC but this would have cost much more than I planned for this. I tried 3 diffrent components with 3 different designs, but in the end I decided to just solder them by hand later.  I 3D printed another referenc model and checked dimensions. I chose a smaller Lipo than I originally planned because it better matched the dimensions I planned :) I had to put VREGIN of the CP2102N to 3.3V because due to my buildin Buckboost converter the CP2102N's isn't used. I rerouted the VBUS_IN trace because I liked to use the full power of the USB to charge the lipo properly. I also checked the battary protection and charging circuit. The WS2812 LED strip is now powered by 5V not only 3.3V because the datasheet suggested doing this. I collected the wishlist on adafruit, proofed all footprints and added a Battary connections Switch so I can turn the dvice completely off if I want to :).

![cart](images/Progress/cart2.png)

Finally I rendered all images, I generated all gerbers and put the board in my JLC cart.

I also wrote the Journal.
Time spent: 10h

## November 15, 2026

I signed in at fabricate.hackclub.com and read all steps wich were need to apply. I upgraded the 3D files in the assembly folder. And did some screenshots for better visualisation.

Time spent: 2h
![Workspace](images/Progress/0FreecadAssembly.png)

![Render](images/Progress/TOP_Render.png)
![Render](images/Progress/Front_Render.png)
![Render](images/Progress/Back_Render.png)

## November 16, 2026

I corrected mistakes in the Readme and deleted Plan B items for saving cost. I added Images to the Journal. I checked the schematic one more time.
Time spent: 3.5h

![Image](images/Progress/Readme.png)

## November 17, 2026

I checked my schemaitc, checked my routing, checked my BOM checked my journal, my readme and everything! I put so much effort into this project and I am so proud on what I did so far. Please support me hack club! <3

![hackclub](images/Progress/hackclub.webp)

Time spent: 30m

## November 18, 2026

I originally planned not to really build a case for this project or at least not to focus on that in the first place. Due to a longer review time I decided to do the housing in the time I'm not able to program my board.

I started with the front cover of the main housing. Iwanted to design it nice so I decided to design Apple Corners with squircles because I watche a Youtube Video about those design choices. [Apple Corner Measurements](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTqRRZXdlO05YG21AnN_aF2f_f9Z7Q6n5NM4jeEUeHe7LnGJeB0dEXu0jM&s=10) . [Video about squircles](https://www.youtube.com/watch?v=wLIgrGAIRsE) .

![apple corner](images/Progress/apple_corner.jpeg)

Time spent: 30min

## November 19, 2026

I added walls to the side of the enclosure. For that I designed slots for SD Card, Sensors and USB-C, Buttons, Displays and Mounting to the PCB.

![Cover](images/Progress/Front-Cover.png)

Time spent: 1h

## November 20, 2026

Before I went on a school excursion I designed the rest of the housing. I desined the acrylic back plate and all the holes necessary for buttons, switches, mounting and holes and the fan. I finished the housing.

![acrylic](images/Progress/acrylic.png)

Time spent: 3h

## November 27, 2026

I added teardrops and Copper GND planes to the Front and Back Copper Plane of the PCB. These are things which are not neccessary but I heard those are good design practises. I stitched Vias and exported the final gerbers. because the changes are so small. The cart and the rest of the images dont change much. I wrote the Journal for the last sessions.

![filled_zones](images/Progress/filled_zones.jpeg)

Time spent: 3h

## December 15, 2026 "Please read my message!"

I got review from Rudy and I was really disappointed: He wrote:

> @benedikt314159, @Rudy sent your project back for changes:
> Hey cool project but you need to make a few changes before this can get approved:

- Your project cost overall is very inflated and needs to come down as this is a tier 3 project currently.
- We don't have infinite money so please get the moq needed. You don't need 5 assembled PCBs
- Source parts from a cheaper provider, adafruit and amazon are overpriced in most cases.
- Your journal entries claim a lot of time but have minimal image proof to back it up. Try to be more detailed with progress images

I wrote him back but he didnot answer until today and now he is out of office until January. So I write my reply here:

Hey Admins,
Thank you Rudy for your review of my project (GitHub/Fabricate)and sorry for the late reply. I had a lot going on at school. To be honest, your reply hit me kind of hard. That’s also one of the reasons why it took me so long to get back to you.

I got the impression that you have some doubts about the time I documented. What might not be immediately apparent is that I went through several iterations of the PCB. For some context, before starting this project I had absolutely no experience with PCB design. I wasn’t even familiar with interfaces like the 8-bit parallel bus that I originally wanted to use for display communication and so on. I went from having absolutely no experience with concepts like ground planes, decoupling capacitors, high-speed signal routing, and return currents to designing a complex PCB with nearly 100 components, combining sensitive analog circuitry, digital communication interfaces, and power management on a single board. For my initial prototype I used my breadboard components like a 2.4"tft lcd shield for an arduino uno, moisture sensors I had at hand and a handful of I2C sensors lying around. I wired everything up on a breadboard and tested my concept. It worked, so I decided to turn my concept into a PCB.

Like I said, I had absolutely no clue where to start. I hadn’t even downloaded any PCB design software.
You can read a lot about this in my journal, but if I understood you correctly, you seem to have some concerns about my logged hours. I can assure you that I did not overestimate the time I spent on this project. If anything, I underestimated it because I rarely included the time I spent studying PCB design guidelines or watching tutorials to learn basic electronics principles.

It took several iterations to get to where I am today. Here’s a very rough overview of what I did:

- I started with all components on one side of the board, but the PCB ended up being too large.
- I moved some components to the back of the board.
- I realized that manufacturing it would be far too expensive.
- I split the design into two stacked 4-layer PCBs.
- I realized that this was still too expensive.
- I redesigned both boards as 2-layer PCBs.
- I shipped the project and received $180 to purchase the PCBs. Unfortunately, that wasn’t enough, so I had to spend an additional $60 out of my own pocket on shipping and taxes.
- The boards didn’t work as intended, so I had to add jumper wires.
- Some of those jumper wires had loose connections, and several features still didn’t work.
- I decided to design another generation of PCBs and put everything back onto a single board, replacing modules with individual components to reduce costs and save space.
- I went through numerous iterations of this latest generation. I changed the mounting method and display size several times, switched the display interface, and repeatedly adjusted the component placement. I also had to rearrange different sections of the board to reduce electromagnetic interference and electrical noise.

All in all, I have applied as many PCB design best practices as possible. I have clearly separated analog and digital sections with a shared ground plane, and I’ve placed the buck-boost converter as far away from the analog section as possible, just to name a few examples.

Considering all of this, I genuinely believe that my project deserves Tier 1!

Regarding the pricing: You mentioned that I should consider sourcing my components from cheaper suppliers than Adafruit or Amazon. However, I couldn’t find the specific parts I needed for this project on AliExpress or from other low-cost suppliers. Adafruit was the only supplier I could find that offered this particular display along with the necessary datasheet. Reliable datasheets are incredibly important for this project. Without them, I would risk wasting money on incompatible components. As for Amazon, I’m aware that Noctua fans are generally more expensive than cheaper alternatives available on AliExpress. However, please consider that I specifically chose these fans because of their features, warranty, and available CAD files. Noctua sells its products through several retailers, and the prices don’t vary much between them. Since my dad has Amazon Prime, I would at least be able to save on shipping costs. I’ve also done everything I reasonably can to reduce the manufacturing cost of the PCB itself. I’ve always taken cost into consideration when selecting components for my PCB. You could ask me about any component on my board, and I could explain its purpose and exactly why I chose that particular part.

If you would like to verify my progress, please check out my Github commit tree or contribution graph. I started this project in April this year and began tracking my progress with Git in June. There were several weeks, and even the entire month of September, when I had so much schoolwork that I barely had any time to work on this project. Despite that, I managed to spend around 185 hours on this project. That’s the equivalent of roughly 7.7 full days of continuous work! Thank you for taking the time to read all of this. I’m really proud of what I’ve accomplished with this project, especially considering how little I knew when I started. That’s also why I was so disappointed when I felt that the effort I put into this project wasn’t fully recognized. I would really appreciate it if you could reconsider your assessment of this project. If you have any further questions about my design decisions, component choices, or logged hours, I’d be more than happy to answer them.

Best regards,
Benedikt Bonerz

![image](images/Progress/image.png)

Time spent: 1h

