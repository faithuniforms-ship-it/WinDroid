# Welcome to WinDroid
This code allows you to run a lite & stable version of "Microsoft Windows 7" on your nonrooted android phone via the use of Termux & Qemu-Package. The code is still in development progress so you might occur potential slowdowns & crashes. If something like this occurs to you feel free to submit an issue in the Issues Tab

Latest Version 1.7 [tested]

installation time 15-45 mins (depending on device and internet speed)

Installation TUTORIAL
Required apps
Termux

You need to download Termux from the following link. Google Play version of Termux is deprecated and will not work


https://f-droid.org/repo/com.termux_1022.apk

Nethunter KeX 

https://store.nethunter.com/repo/com.offsec.nethunter.kex_11407306.apk


(optional) Hacker's Keyboard 

https://play.google.com/store/apps/details?id=org.pocketworkstation.pckeyboard&hl=en&gl=US


Minimum requirements for android device
Android 7.x+

3gb of ram (4+gb recommended)

5gb of free storage space (8+gb recommended)

Fresh installation of termux from our source/F-Droid (play store version will not work)

[optional] bluetooth keyboard and mouse (for better use experience)


Tutorial


1.Open Termux

2. Copy code

rm -f "setup.sh" && curl -O "https://raw.githubusercontent.com/AKPR2007/WinDroiD/main/setup.sh" && chmod +x setup.sh && ./setup.sh


3. Paste code in Termux and press enter

4.Wait for installation to finish

5.To start machine type ./win7 in Termux and enter

6.Open NetHunter KeX

7.Type 127.0.0.1 in address and 5903 in port

8.Click connect and enjoy

Execute code
rm -f "setup.sh" && curl -O "https://raw.githubusercontent.com/AKPR2007/WinDroiD/main/setup.sh" && chmod +x setup.sh && ./setup.sh

You will need to grant storage permission to termux when a pop up comes up (if you haven't setup storage already)

When the setting up is completed you should see a output like this setting up is finished now run './win7' to start windows 7!


