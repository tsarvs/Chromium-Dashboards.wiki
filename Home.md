#Welcome to the Chromium-Dashboard wiki!

##SD Card Configuration
First off, download the SD card formatter. This is used so that the raspberry pi will be able to interact with the SD card.

Download:  
[SD Card Formatter 4.0](https://www.sdcard.org/downloads/formatter_4/)

Install the formatter according to the setup software, and once finished, run the fully-set-up program. In order for the SD card to be correctly formatted, the FORMAT TYPE must be set to QUICK and the FORMAT SIZE ADJUSTMENT should be ON.

![The Card Formatter Program](https://www.blackvue.com/wp-content/uploads/2016/04/sd-formatter.png)  

Once formatted, we must install NOOBS onto the card. For this project we are using NOOBS 2.0.0, so download the zip from [The Raspberry Pi Foundation website](https://www.raspberrypi.org/downloads/noobs/) and then extract it to your card so everything is unpackaged. Once you do that, safely eject your card, put it in the pi, and boot that sucker up!

Note: If you use the QUICK FORMAT TYPE and it does not work your first time, try formatting the card again, but this time select FULL (OverWrite) for the FORMAT TYPE.  

##Configuration
If everything worked out, NOOBS should have been able to successfully boot onto your pi. For our operating system we will be using Raspbian Jessie with Pixel (Kernel v4.4), so install that onto your pi and wait patiently.

Now we have a fully functioning desktop computer. Similar to clay or play-doh, our raspberry pi is ready to be molded into whatever we want it to be. For this project, the main purpose for the raspberry pi to show a URL dashboard on startup. A URL dashboard is similar to a web browser, but the difference is that no border, no search bar, or no scroll slide is seen on the dashboard, giving it a clean appearance.

Note: For other OSes -- and even different versions of the same OS -- the location of the configuration file will probably be slightly different that the one we are using for our Raspbian. As a next step in this project, I want to try and extend the config capabilities to multiple configurations. For editing the pis config file, always use the CLI because it is a very powerful tool to have. In order to make changes to our version of raspberry pi, we will need to make changes to the following location:

`~/.config/lxsession/LXDE-pi/autostart`

So download the files on this repository, and put them on your pi. For ease of configuration, all you have to do is run the setup script using command prompt. What this should do is put all of the dashboard files onto the desktop, and then automatically copy our version of the config file over to the raspberry pi's config file location.

As a default setting, the config is set to only show one single URL (default: www.google.com). If you wish to change the URL, go to the location of the raspberry pi's working config file and change the URL behind the @Chromium-browser command.

If you wish to enable the rotating dashboards, go to the pi's working config file and comment out the following line:  

`@chromium-browser --noerrdialogs --kiosk www.google.com`

##Javascript

The javascript is used by the dashboard browser to iterate through an array of URLs and respective set times. 

The first step is editing the javascript files to add URLs and their show length. To do this, we must use the following syntax:

`urls.push('http://www.drawingwithnumbers.artisart.org/');`  
`times.push(60);` 

These lines should then be added to the startURLRotation() method.

Once that is done, all we have to do is change the config file so that it displays the javascript upon boot, so go to the pi's working config file location.  
Comment out this:  
  
`@chromium-browser --noerrdialogs --kiosk www.google.com`

Uncomment this:     

`##@chromium-browser --noerrdialogs --kiosk ~/Desktop/res/dashboards.html`

If you're javascript is in a different location, then you will have to update the location in the working config file. Once your javascript is correctly set up, and your config file is addressed to point to the javascript, then all is done. Reboot your pi, and sit back and see.
 
##Run
Now that everything has loaded, and your dashboard is fully working, you will only be able to view and explore the URL shown in the kiosk. If you want to access the CLI in order to gain more functionality, all you have to do is hit 'CTRL + ALT + F2'. From here you can do whatever the raspberry pi's command prompt empowers you to do.