#Welcome to the Rotating-Chromium-Dashboard wiki!

##SD Card Configuration
First off, download the SD card formatter. This is used so that the raspberry pi will be able to interact with the SD card.

Download:  
[SD Card Formatter 4.0](https://www.sdcard.org/downloads/formatter_4/)

Install the formatter according to the setup software, and once finished, run the fully-set-up program. In order for the SD card to be correctly formatted, the FORMAT TYPE must be set to QUICK and the FORMAT SIZE ADJUSTMENT should be ON.

![The Card Formatter Program](https://www.blackvue.com/wp-content/uploads/2016/04/sd-formatter.png)  

Once formatted, we must install NOOBS onto the card. For this project we are using NOOBS 2.0.0, so download the zip from the raspberry pi foundation website and then extract it to your card so everything is unpackaged. Once you do that, safely eject your card, put it in the pi, and boot that sucker up!

Note: If you use the QUICK FORMAT TYPE and it does not work your first time, try formatting the card again, but this time select FULL (OverWrite) for the FORMAT TYPE.  

##Configuration
If everything worked out, NOOBS should have been able to successfully boot onto your pi. For our operating system we will be using Raspbian Jessie with Pixel (Kernel v4.4), so install that onto your pi and wait patiently.

Note: For other OSes -- and even different versions of the same OS -- the location of the configuration file will probably be different that the one we are using for our Raspbian. As a next step in this project, I want to try and extend the config capabilities to multiple configurations



##Javascript

##Run

