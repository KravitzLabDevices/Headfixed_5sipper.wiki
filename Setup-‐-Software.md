Setup information for hardware and software

# Arduino - Start-up
## Set-up for arduino environments
Download the Arduino IDE [here (for Win64)](https://downloads.arduino.cc/arduino-ide/nightly/arduino-ide_nightly-latest_Windows_64bit.zip)
NOTE - If you download all arduino libraries FIRST, you will not need to add them to your environment, the bootstrapper will do so for you.

All Arduino Libraries are held [here](https://github.com/KravitzLabDevices/Headfixed_5sipper/tree/main/Setup/Arduino_Libraries), or accessed via Headfixed_5sipper (main) >> Setup >> Arduino_Libraries
> Download all Arduino libraries (as .ZIP files) and upload to Arduino IDE via Sketch (top-left corner) >> Include Library >> Add .ZIP Library

Add your Adafruit boards to your Arduino IDE: 

    Go to tools >> Boards manager >> Search "Adafruit SAMD Boards" 
    Add the Adafruit SAMD Boards by Adafruit in boards manager.

In your environment, if using Arduino IDE to flash Adafruit chips, you can add this URL: https://adafruit.github.io/arduino-board-index/package_adafruit_index.json to the Additional Boards Manager URLs option in the Arduino IDE's Preferences menu: 

    Open the Arduino IDE and navigate to Preferences
    Add a URL to the Additional Boards Manager URLs option
    URL for Adafruit Boards: https://adafruit.github.io/arduino-board-index/package_adafruit_index.json
    Click OK to save the new preference settings

The Board Manager will automatically pick up new Adafruit boards and updates to existing boards each time it's opened. 

You can also install Adafruit libraries using the Library Manager interface in the Arduino IDE: 

    Go to Sketch > Include Library > Manage Libraries
    Search for the library you want to install
    Select the latest version
    Click Install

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
9. customDelay.ino >> customDelay(int milliseconds) | does nothing over _milliseconds _of time and updates display after delay. This allows gravity-fed alteration of dispensed volume

# Bonsai - Start-up
## Download and initialize Bonsai
Download the Bonsai installer [here](https://bonsai-rx.org/docs/articles/installation.html), and if applicable the portable .ZIP folder

## Setting up your environment: 
You can use Bonsai.config from a previous user of Bonsai to record installed dependencies for a setup (stored in same location as executable) >> Finds and downloads all packages necessary to recover the expected state. 
OR follow the following list of packages: 
1. AForge
2. AForge.Video
3. AForge.Video.DirectShow
4. Bonsai
5. Bonsai - Allied Vision Library
6. Bonsai - Arduino Library
7. Bonsai - Audio Library
8. Bonsai - CMT Library
9. Bonsai - Core Library
10. Bonsai - DeepLabCut Library
11. Bonsai - DeepLabCut Design Library
12. Bonsai - Design Library
13. Bonsai - Visualizers Library
14. Bonsai - Dsp Library
15. Bonsai - Dsp Design Library
16. Bonsai - Editor
17. Bonsai - Ephys Library
18. Bonsai - Ephys Design Library
19. Bonsai - Harp Library
20. Bonsai - Numerics Library
21. Bonsai - Osc Library
22. Bonsai - Photon Counting Library
23. Bonsai - Player
24. Bonsai - PointGrey Library
25. Bonsai - PointGrey2 Library
26. Bonsai - Scripting Library
27. Bonsai - Shaders Library
28. Bonsai - Spinnaker Library
29. Bonsai - Starter Pack
30. Bonsai - System Library
31. Bonsai - System Design Library
32. Bonsai - Video Library
33. Bonsai - Video Design Library
34. Bonsai - Vision Library
25. Bonsai - Windows Input Library
26. CMT.NET
27. FTD2XX_NET Managed Wrapper
28. IronPython
29. IronPython Standard Library
30. ScintillaNET Source Editing Component
41. Math.NET Numerics
42. Neurophotometrics
43. Neurophotometrics.Design
44. OpenAL Redist
45. OpenCV Overlay
46. OpenCV.NET
47. OpenTK
