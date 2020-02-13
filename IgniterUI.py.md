# Intro
This is the main file of the IgniterUI. Ideally, this file should be stipped down to only the directing of the program's elements, and shouldn't have a bunch of data managing "cluttering up" the code. It is intended to be very straight forward in the sense of: If this event is what's triggered, then this stuff happens. Everything else that's "under the hood" type of code, should be moved to another file and referenced. Most of the raw code, and this version of the wiki page of the UI, was written by Thomas Francois [KXØSTL] (ver. Feb 12, 2020)
# Imports
The python packages needed by IgniterUI are listed here. These include other python packages, as well as our own .py files located in the GSModules folder. You can learn more about [installing packages here.](https://packaging.python.org/tutorials/installing-packages/)
# Global Variables
* valves:
  * stores states of the 6 valves on the Arduino, as well as the image ID on the diagram
* buffer:
  * as serial data comes in from the Arduino, this string variable holds all bytes sent over the serial connection. New bytes are appended to the string, and is to be parsed for a complete data packet when the ascii char '0x04' appears.
* dataString:
  * after the buffer string is parsed, the actual data of the packet will isolated and stored in this string. If you want to work with the data that comes across from the Arduino, this is what you will use.
* ser:
  * serial port object, used for connecting to COM port with an Arduino
* fileLogger:
  * object used for logging data to a file, explained more in Logging.py
# Main Loop
The 4 Main Blocks
* Initial Config
* Main UI Events
* Parsing Serial Data
* Reacting to Serial Data
## Initial Config
* Configure Window
* COM Connecting
## Main UI Events
* Diagram
  * Reacts to clicking on central diagram. The X and Y coordinates of the mouse are stored as variables, and can be used to interact with icons on the diagram
* COM
  * Connect: Connecting to COM port selected by dropdown menu
  * Refresh: Refreshes the dropdown list of available COM ports
  * Enquire: **OUTDATED**
* Dropdown
  * **IN DEVELOPMENT**
* FileIn
  * Starts and stops file logging
* Valve
  * Directs Arduino to toggle specific valves
* Stage
  * Hotkeys to instruct Arduino to configure for particular mode of operation
## Parsing Serial Data
This code is identical to what's in serialPacket.h, it's just been reformatted to python. The basic overview of what's happening here is we are taking the string of characters that came in over the serial port, and separating the different parts into separate pieces/variables. "packet_type" holds a 1 character string that we can use to determine the intent of the message sent by the Arduino. "dataString" holds the string of characters sent by the Arduino, also known as the "payload" of the packet.
## Reacting to Serial Data
This part of the code has a similar structure to Main UI Events, but relies on the packet_type variable.
* Packet Type: Q (Enquiry)
  * Payload (4 bytes) indicating the type of microcontroller on the arduino. Current supported MC's are ATmega "1280", "2560", "328P", "0168"
* Packet Type: D (Pressure Data)
  * Contains the raw analog pin values for the 4 pressure transducers
  * Format: ["A", ####, "B", ####, "C", ####, "D", ####]
* Packet Type: M (Message)
  * Status message from the Arduino
  * Some messages are used to set the color of stage buttons
* Packet Type: V (Valve Commands)
  * Packet contains 6 bytes in ascii, 1 or 0 representing opened or closed state of each valve