#Troubleshooting and FAQ

##Before doing anything else  
- Take a break, ideally overnight. It might be something really obvious (on breadboard, I've often torn up a circuit that wasn't working, before realising the power wasn't switched on)  
- Check the soldering on every point. I sometimes tack one pin on a PCB socket, then forget to do the rest, which gives lots of spurious inconsistent problems  
- If you can face it, check every resistor value  
- Check the orientation of every diode, transistor, LED and IC  
- Have you installed the ICs?  
- Have you loaded the Radio Music firmware (the hex file) onto the Teensy? 
- Are you using inputs as outputs, or vice-versa? (This is a classic guitar pedal building mistake)

#FAQ  

##What does this module do?  
This module is a sister to the [Mikrophonie Contact Mic Module](http://musicthing.co.uk/modular/?page_id=973). The Mikrophonie picks up physical vibrations, while Pickup can hear electromagnetic vibrations. Guitar pickups are designed to convert vibrating metal (strings) into audio, but single coil pickups are also notoriously susceptible to interference of all kinds; hum from transformers, fluorescent lights or even radio signals.  
  
This is a module for experimentation; some of the things you might like to try:  
- **A mobile phone** held near the pickup creates wild buzzing. On an iPhone you can hear the capacitive screen reading your finger's position, and different apps sound different. I wonder if old analog or GSM phones sound different.  
- **Cheap digital electronics** usually sound interesting; I have a cheap bluetooth mouse with flashing multicolour LEDs that sounds incredible. Analog electronics are usually less interesting - it's the audio-rate modulation from microcontrollers that is audible.  
- **Tuning Forks** should stimulate the pickup nicely. The RCA Mark 1 Synthesiser had fixed oscillators built around a tuning fork in a feedback loop. You can buy sets of chromatic tuning forks on Amazon for widely differing prices - some are used in some kind of alternative therapy, and cost a fortune.  
- **Motors** 
- **Music Boxes**  
- **Ballbearings** I haven't tried this, but I wonder if a petri dish of small ballbearings would sound interesting 
 

##What pickups do I want?  
The module should fit standard Stratocaster-style single coil pickups. The cheapest pickups seem to have big magnets on the back, and the module is designed to be deep enough to fit these. Nicer pickups will fit even better.  

##Where do I get guitar pickups?  
Many people buy cheap Squier / Made in Mexico Fender guitars, and swap out the pickups. If you search eBay for "squier pickups" there are usually some for sale for £5-£15. They normally come in packs of three - the normal Strat setup. 