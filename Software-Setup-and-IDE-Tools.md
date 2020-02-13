# Intro
This wiki page outlines the coding software used, as well as some cool tools that you might find handy. Most of the raw code, and this version of the wiki page of the UI, was written by Thomas Francois [KXØSTL] (ver. Feb 12, 2020)
# Python
## Installing Python
This code was created using the latest version of Python. Some useful links to python beginners trying to install python onto their computers:
* [Main Python Website](https://www.python.org/)
* [Python Downloads Page](https://www.python.org/downloads/)
* [Getting Python Installed on Windows](https://docs.python.org/3/using/windows.html)

Something Also Useful To Do
[Remove Windows 10 256-char file limit](https://www.howtogeek.com/266621/how-to-make-windows-10-accept-file-paths-over-260-characters/)
> This tutorial assumes the registry file you're attempting to edit already exists on your machine, it likely doesn't so create one!
## Required Python Packages
You will also need the python packages used within this file. The following are the packages required along with a tutorial for n00bs: [Installing Python Packages](https://packaging.python.org/tutorials/installing-packages/)
* PySimpleGUI
* PySerial
# Arduino
## Choosing an IDE
As of Feb 12th, 2020 the main IDE used for the coding of the Arduino hardware was Atmel Studio 7. There are many reasons for this, namely because the Arduino IDE is stupid for large projects. You will still need the Arduino IDE to load code onto the board, but we can tell Atmel Studio to do that through the Arduino IDE. I guarantee there's a better way to do this out there, but this is what works for me:
* [Download and Install Atmel Studio 7](https://www.microchip.com/mplab/avr-support/atmel-studio-7)
* [Download and Install Arduino IDE](https://www.arduino.cc/en/main/software)
* [Getting Atmel Studio to Upload to Arduinos](https://medium.com/jungletronics/how-to-load-programs-to-an-arduino-uno-from-atmel-studio-7-83c8dd8d175d)
## Debug Tools
For debugging serial, there's really only 1 tool I would recommend for the job.
* [RealTerm](https://sourceforge.net/projects/realterm/)
* [Null-Modem Emulator](https://sourceforge.net/projects/com0com/)

These tools are probably a necessity and helps give you a better understanding of how your data is being interpreted between different encoding schemes. RealTerm is like Putty but 1,000x better. Once you install it and play around a bit you'll see why. The Null-Modem Emulator is great because it allows you to not only connect your Arduino to RealTerm, but also the IgniterUI. The program creates "virtual COM ports" that you can connect together.
> Make sure when you create a pair, to check the "use Ports class" option for both sides of the pair! Otherwise, the IgniterUI might not be able to find them.