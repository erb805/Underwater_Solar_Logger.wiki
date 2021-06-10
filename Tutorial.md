# Step 1: Setup

-Install Arduino IDE (see downloads page on this wiki)

-Check and make sure SD and wire library are included when viewing library list
![](https://github.com/erb805/Senior-Project-Photos/blob/main/Install_new_lib.png?raw=true)

if not, click "manage libraries" and add them

-Install the Adafruit_INA219 library using Arduino's built in Library Manager

-Install IRLibAll Library
Follow this [tutorial](https://learn.adafruit.com/using-an-infrared-library/sending-ir-codes?view=all)

# Step 2: Code
-download both the IR_TEST_V2.ino (Solar Logger) and IR_RECEIVER.ino (Receiver)

# Step 3: Hardware

You will need the following Hardware:
![](https://github.com/erb805/Senior-Project-Photos/blob/main/BOM.png?raw=true)

Wire up the logger and receiver according to the following circuit diagrams
![](https://github.com/erb805/Senior-Project-Photos/blob/main/Complete_Logger_Diagram_bb.png?raw=true)
![](https://github.com/erb805/Senior-Project-Photos/blob/main/Receiver_wiring_diagram.png?raw=true)

# Step 4: Install Python 3
Install python 3 on your windows machine [Link](https://www.python.org/downloads/)

# Step 5: Microcontroller Setup
Connect both receiver and solar logger to your computer
Upload the corresponding Arduino code to the respective boards (you will need a micro usb cable)

# Step 6: Acquire a tv remote
Once the hardware has been setup, and Arduino code uploaded to microcontrollers, press the '1' button on your remote
This will put the solar logger into the "record data state"

# Step 7: Run the python script
run SerialDataLogger.py with the receiver plugged into your computer
I like to use pyIDLE for this
Make sure the serial monitor on your Arduino IDE is closed
This program is now listening for packets

# Step 8: Attempt to read data
For help on this, please see video demo on Testing Page of this wiki
