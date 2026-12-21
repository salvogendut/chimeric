---
title: "Woemega again"
date: 2026-11-22T13:30:01+01:00
draft: false
---
Back to getting bored here , I just wanted to give you guys a little update on how things stand with my projects: On the hardware side I
have been fighting a bit with the 2 MSX omega boards I own. The original board has been working well for quite a while but recently it stopped
working altogether and I had to ask Uriel(my OpenAI assistant) for help to debug it. In both episodes everything was caused by a faulty batch
of 29F040 ROM chips. Incredible as it is, good quality ROM chips make the difference on this board. The second Omega I own (which I made because essentially
I had a lot of spare chips from the first one) was missing the VDU chip. I ordered V9958 from a Japanese seller, on Ebay,  at a higer price than usual (but being Japan 
I trusted them, which was a mistake). When the package arrived I was so excited! My excitement turned very quickly into sour bitterness as I discovered
the seller shipped me a V9938 instead. I also had ordered a spare from the usual AliExpress chinese seller. That one was a complete fake. So now I have 
two VDU chips: one is a fake and the other is a (working) V9938. I had to install an extra transistor on the board and move a couple of jumpers to have it
properly working in the Omega but it does work beautifully. In the meantime I am requesting a refund from both vendors and if the Japanese guy is ok I'll propose
to keep the V9938 if we ca make a deal. We'll see.

Another important success has been the building of a couple of MSX cartridges. I have successfully built a MSX picoverse 2350,
a couple of WonderTang and a MSXhdmi_tn20k. They all run beautifully. I am especially impressed by the Tang Nano and it turned 
a simple MSX1 into a super MSX2 machine using the 'Goauld' from the [MSX Asgard](https://github.com/jabadiagm/MSXasgard_tn20k/) project.
A word of advice on the latter, you REALLY REALLY TRULY need authentic 74LVC245 chips (I got mines from Mouser Italy) or else you are bound
to see all kind of weirdnesses with the WonderTang. In my case everything seemed to work with the AliExpress chips but for the keyboard.
Once I replaced them all was peaches and cool beans

As for the software projects I will write a new post soon.
