Setup information for hardware and software

# Arduino - Start-up
## Set-up for arduino environments
Download the Arduino IDE [here (for Win64)](https://downloads.arduino.cc/arduino-ide/nightly/arduino-ide_nightly-latest_Windows_64bit.zip)

All Arduino Libraries are held [here](https://github.com/KravitzLabDevices/Headfixed_5sipper/tree/main/Setup/Arduino_Libraries), or accessed via Headfixed_5sipper (main) >> Setup >> Arduino_Libraries
> Download all Arduino libraries (as .ZIP files) and upload to Arduino IDE via Sketch (top-left corner) >> Include Library >> Add .ZIP Library
## Arduino Functions 
Load the functions from [Arduino Code](https://github.com/KravitzLabDevices/Headfixed_5sipper/tree/main/Arduino_code) into your Arduino IDE. 

Descriptions of functions: 
1. Button.ino >> checkbuttons() | Allows adjustment of spout in boot-up while checking buttons B & C, runtime updated on OLED screen. 
2. Dispense.ino >> dispense(int selection) | Dispenses appropriate amount of solution through the spout _selection_. Volume is pre-set **requires editing: switch statement and global variable volume should be implemented**
3. Display.ino >> UpdateDisplay() | Updates OLED display
4. Retract_Extend.ino >> retract() - allows retraction of the spout via servo || extend() - allows extension of the spout via servo -- implemented to go to position pos (defined at Arduino boot) **requires editing: closed-loop with lickometer to adjust if over-extended/not far enough**
5. Rotate.ino >> spoutPosition(int num) | Uses _num _to define which spout is being used, and rotates the spouts such that appropriate spout is in front of mouse. 
6. Timeout.ino >> timeout(int low, int high) | Uses a a timeout of random duration between _low_ and _high_ seconds to prevent continuous trials
7. Tone.ino >> playtone(int frequency, int duration) | Plays a tone of _frequency_ pitch for _duration_ time || noise() | Plays a random set of tones (20ms each) for 1 second (50 random tones)
8. Wash.ino >> dispenses through all 5 ports, to be implemented with EtOH and H2O
9. customDelay.ino >> customDelay(int milliseconds) | does nothing over _milliseconds _of time and updates display after delay. 
