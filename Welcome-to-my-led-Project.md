## Introduction
To give some context I have a bedroom with wooden slats running vertically down one wall that allows a rear mounted light to shine through the gaps. It was a bit of a feature in its day but one of the fluorescent bulbs now needs changing and I saw this as an ideal opportunity to give the wall a revamp. To get a better idea, I've provided a photo of the current setup
![Bedroom Wall](https://lh3.googleusercontent.com/RtzNk7qyHlyJlUQlyIO-JikH6X0IBAqdhQ5YqB316gs5gJXYwrOfIOjW20WjeJuioIa4GVz04lIzFuJf_9zHw4TrniV1cFaApz4bcZ-Iy--w2UJ0WabR7YxNVtpTnn1aTtn1cJzDjG9pxX275BCBPCmBwRG2ovjY4ITgwXz4I8Nn-H_-sJCfvYZTkV-Q15Q9HkQndVVGu6eVORbjvPix1DkYj1N-aa8Vh1_jkC4eK42BdeXR052MuiCLKUc3nRtHimHijYG61XJybRpLNuC-znrjQUnrdi7x2mO1En4bDpdI96nsVw2IfapWYug4AZSA6sKW3yrM4mGh2gl22ykOWqay-rfY7kjQPdEWxYsZDEb2alE5_dlFKofTmYq51eLe1JTXcsoDy0rKB6KfrTeheW_gO0dceJ7_puXoc4hMgooP0WoHDbJEIzsuASSXot_GWqEI06ywW80XGf0FV6o0W_1b9wViYIgRLwYB1OlH9dBNOlKjLDjCl8f9qYXev2vBjvAZ8aoUxsymZ2SWw0xYSKPc53mv_DwcmfbC8FTgyPjyaOjHrmb8A3r0PVc5tjzkfY3aC0H1LGcsEwpmvynVprGQ1jHhPhlkByQZ4uv2OuAdQT5YuQzGkKTb6jatpQEDohr50GukbrY4tL7e3uhbQTGf9Gdkihefcquzt6Ix88Q3BRDWHa2wol666DYHqOyU5VUIiqtaqGRPZhPKT7AZs_0JNI6-hMXl-ob9m0cqne2INDKjyupd4zE=w637-h437-no)

(Of course this is a mock-up, I'm not showing everyone my unmade bed!)  
My intention is to do away with the fluorescent bulbs and replace them with awesome leds.

## Hardware
### Choice of LEDs 
I'm going for ws2812b strip leds - I just love the idea of being able to totally control the colours of each individual led. It does this by having three mini leds (red/Green/Blue) condensed into each led with a data signal telling them how bright each of the sub leds should be.
### So how many should I need?  
There are 19 gaps and each gap is 1.3 meters tall so that makes a total length of just under 25 meters. And with this simple calculation in my head, I nearly bought a staggering 1500 leds! Hey - we like a bit of heat in our bedrooms but I sure as hell don't want to set my bed on fire! So I revisited the numbers and realised I could save on leds by not having any that are masked by the bed. This meant I had 4 regular lengths on each side of the bed with 11 short lengths running above the head board. I also saved by going for 30 leds per meter rather than 60. This brought the grand total to 450 leds. That's better I thought and banged out an order for three 5 meter lengths at 30 leds/meter. As a last minute gesture I went for the waterproof version as I thought it may give me some leeway for defusing the lights. Flash backs to the shocks I got from EL wire also steered me toward 5 volts rather than 12 volts.

### Choice of light diffusion
Worried that I may have been a bit mean with the density of lights, I turned my attentions to light diffusion.  
i.e get the light to spread out rather than remain as laser pricks of light  
I tried various materials. Tissue paper worked fine as heralded by many people on the web but I ultimately went for Ethafoam STPE200. I discovered it by chance whilst improvising and found the foam that my micro-chips were mounted on for safe passage in the mail also served as an excellent diffuser. So I'm going with that.

### Choice of power 
Again a little maths was required here. Each led is capable of taking up to 60mA so in theory there will be a maximum take up of (60/1000 x 450) 27 amps. Hmmmm . . . that seems like a huge amount!
I mean, we have our big UK appliances fitted with only 13 amp fuses! What's going on? Once again a vision of my bed literally going up in smoke sprung to mind. Again I revisited the maths and realised that 13amps at 230 volts (2990 Watts) is a hell of a lot more power compared to 27 amps at 5 volts (135 Watts). That's not so bad - I can live with 135 watts. In fact, when used in practice, I'll probably draw less than half of that because the three primary led colours (red/Green/Blue) only take up a third (20mA). That said, this is not a table lamp project and a 2 amp USB is not going to come close to providing sufficient power. I needed an external power source to switch me from AC mains to 5 volts  so I logged on and purchased myself a metal cage power block capable of delivering 30 amps at 5 volts.

### Choice of led controller
Well, I want something to drive the leds and have super connectivity (WIFI and Bluetooth) so the lights are really easy to control. The ESP32 devkitc seemed an ideal candidate so I logged on and bought myself a few. Thankfully the devkit can take 5 volts directly from my power pack and reduce it to the ESP32 native 3.2 voltage. However this leaves us with the GPIO pins only delivering 3.2 volts so I bought a stepper to hike the voltage back up to a compatible 5 volts for the led data-in terminal.

### Other hardware to consider
Whilst I feel this project is always threatening to overwhelm me with its sheer scale, there are some benefits. For starters, room for everything to fit will never be an issue with the generous cavity behind the slats. This means that rather than soldering the led strips together, I can use those handy led strip connectors. Another thing in my favour is that I already have a power supply behind the slats with sufficient room to house my power block. Finally I'm looking to achieve a solid reliable build so I'm going to house the electronics in a handy ABS enclosure.  

But first lets finish off the hardware with my first draft schematic of how I am going to wire the whole thing up 

![Schematic](https://lh3.googleusercontent.com/gutQDc-pn3cb0mwIMUnczjtf9aqKVYsjXbqROA7G8SsAeD2O7J2EKY7SWpeaDcH_yH16Xh7DF6trKezfeCJ8UIADP0uX3coGmYdz23JfQnKtw4bmCrVVL2_TSW8xNrkswdp8GJjNrZ7Vq3FGYBqv0qgcyzDL1ZabfdYf3O0qlVmnD95UwkDXC3GYDwH3B2Hzjr-XXCrq29qf-1fV_y41qycMWB5rdsWcg0ndsOPJtG-lkaq0xx9j4z3U9ovpys3QsN5wkvEVezvGIIlSYRRP7Knms5OrSI2446lCyLZZmseT85ekSBQiHo_sZUro3WOrtnREeaojAWTe5XVZmZJ_d9hI6Sux2y9O3UE7TkZFGvboCQ_gsJ6IA2_m_TmK0HTU3jm9adTm8oIjd_qHgPyPlGaTJkiwlLz6ncs877Hrp64PTRE58XSrCo97ONWCi3u84JSQtZQ9XC6Suhq6LmawMFJzOKN1t2EhIWbma51PHZZ1LYtdxOnMEfygF6ehCmsECRBeAJ7QGcGKrzTDvicYVgT85XmN8qQeuebQc2MEWiC_C-k3SMHYDAnVPhh2kiLSzop6vWH04YfUYP4BBBiwhIAK1bLYF_WQ7VYmh1lE7BvOhH8S9Zk6mtvm6z4WP17JWgZ16nNLmnzDz7yiZedZEygVl1ewXxZjz9AJvKKIBg4ztPrH_TpC6qybQhbzRzxup4x8EdVPpBNHloFZYvB3ypugwd9MI31yj6ruwRVMD4CgdIAjvB-QSiE=w505-h824-no)

As you can see, I've pretty much discussed most of the elements already (LED strip, Power supply, ESP DevKitC board, voltage stepper). A few additional points to note are 
* I've added a capacitor and a resistor to smooth things out and hopefully extend the life of the led strips. 
* The schematic illustrates how the components will be partitioned inside and outside of the PCB enclosure.
* The schematic also pays tribute to the notorious voltage drop that long led strips suffer. Rather than powering them from one end, voltage is applied at intervals along the length of the led strip.
* I have a barrel connector for the power and a single pin for the data line

One thing the schematic has failed to illustrate is that I'm going to solder a single row header to the board so that I can remove and mount the ESP32 dev board easily
### Matrix Opportunities
So as I am thinking through this project I start to realise that rather than working with individual vertical strips I'm in fact building a massive matrix (all be it an irregular shaped one) and there could be opportunities that I didn't initially realise. Granted, the setup is not conducive to displaying say scrolling text but what about, say a flag, perhaps I could animate the leds to make it look like a waving flag! So I got serious and drew up a schematic in excel and came up with this  
![Matrix](https://lh3.googleusercontent.com/QqhXNFLSgbw9qlNcR7fE1dV6Y3L6lcbik1eD9DhauO59KXgCFtFLkmenPd_A_cGf_sSA-aOTaPQFrcA9nJegz91oDXXomgl4NykD3IHJhcXMF1mm-v6jkn2gGshf0Wzm2aYSgoylgaNtXkjG-MNsZiJCNWd1ta6ycvbepTKGKfEy-UcUkQ43Q1xUQ7GHbb1dOlftyWr1JNJ-RR1fXIqf8zULB4I_1W3XfLkQLVIKMxoQTFJ6hVg4Z9uLW9SJVYLqDpEogPx_wrnb4rNnN5vhv7ADUybHHfHcvTNJM0dn56qEIIZA8YGBYJ1uuLObpK80U6RLaJ_wSC0HOx9-II216uFDp6hvOtGLrIuM4Kuiu7RB3iULU4m-OPwOLdKTuRWlBTFWixG4cF0XqxNXlUNjiknNe6-4_Y1HyPtw9lOE75MdCzfBmBdpWPlgEHPMHquqo9XB3Hu3P0ter1KihDGVD24yG-9ZuwdWz8gQnO8h-KAH7sV1GZqjHtg54GTmX78-apF0YujppZG8kjcCNkMr1cz2VmHRLYk_bugt3yUifhBCV2hLl31skcwfzvoKjjvwEoxdoWq2LYwN2tvHYmRMoeAGYbAt6NIB9wWOF6712TNrgtWPG8AzrOUoakprEORgwzpqRrMBWG5yiqJkxClvDNNIcjpSTdUXQrTXt36C_qbctQ7Cxo8vYcthovCfVnkdiVjEcjmuI9vpojLgYL18_44b4_IYrb6cbs02Z0PuteXmdmrPcsZLta4=w724-h507-no)

OK, so you may have to screw up your eyes and step back a bit, but a union jack (UK Flag) is undeniably there - How cool is that?!
I particularly love this idea as my place is in France and I love the rebellious taunt from my bedroom :-)

If you take a closer look you'll see some arrows that snake back and forth. These are simply there to indicate that rather than many strips it is in fact one large strip that winds it's way back and forth serving the matrix. I have even placed some numbers at the top and bottom of the columns to represent the serial positions of the leds on the large strip. The first led in the strip is represented by 1 in the top left and the last led is represented by 447 in the bottom right with interim values dotted across the top and bottom of each column

This hardware configuration (irregular matrix/serpentine path) is a good match for the real world situation that I was presented with, but it's going to leave me with some challenges from a programming perspective. 
 
## Software
So what's out there? 
Well we have three major contenders:
### 1. Adafruit_NeoPixel    
Adafruit were the first guys on the scene. After all, if you are selling led strips it makes sense to accompany them with freely supplied/supported software. That said, they acknowledge that FastLED is better suited for more ambitious projects.  
### 2. FastLED  
I like FastLED. It's mature and lives to a great ethos - Fast is GOOD!  
Whether its 
* led frame rates. 
* Becoming accustomed as a beginner or 
* Coding your own stuff  
They make every effort to ensure your experience is FAST!
They also support a wide range of chipsets so if you decide to switch chipsets - zero pain. Or perhaps you run with a different chipset in your next project, you can stick with FastLED and continue to leverage all their great time saving functions  
### 3. WLED  
AIrCoookie and his contributors are the latest kids on the block. They have made incredible progress mopping up the best of breed in their path (yep - they've even sucked in some of the best features of FastLED) They also neatly side stepped the one weakness plagued by FastLEDs - [painful integration issues](https://github.com/FastLED/FastLED/wiki/Interrupt-problems) when trying to combine other great features. WLED on the other hand delivers the full Webserver/LED package in one go - BOOM!  
In fact its level of connectivity is very impressive including smart app, Infrared, Blynk, MQTT plus many other interfaces.

And in the end I went for . . . FastLED. Surprised?   
Ultimately I'm not yet convinced it is the right move, but I had written a bit of code for FastLED and have learned to appreciate all the time saving functions that its library exposes. And to be honest WLED looks a little overwhelming with all the functionality it provides and dare I say it - feels bloated. For instance, it took me a few hours to load all the 16+ WLED  dependant libraries and finally get a clean compile.  
By contrast as the name suggests I had FastLED up running in no time. I also had the added advantage of finding [Jason Coon's](https://github.com/jasoncoon)project on github - [esp32-fastled-webserver](https://github.com/jasoncoon/esp32-fastled-webserver)
A FastLED webserver solution where the interrupt/integration issue had been properly addressed.  
Perfect -Just what I need!  
  
And so on to [my coding changes](https://github.com/Charles-Goodwin/esp32-fastled-webserver/wiki/Code-Changes)
 






 


 






 