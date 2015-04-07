## MUMT307 Project Winter 2015

**General outline:**

My project is to implement digital audio synthesis and effects on the Arduino. 
Current plan is to roughly follow the tutorial for a simple audio player using a DAC and a micro-SD card shield. [https://www.sparkfun.com/tutorials/160] I plan to make modifications to add potentiometers allowing more direct user action; the tutorial creates a WAV player which is less interesting to me. I'm planning to create sine waves using low and high voltages, and then have tables stored on the SD card which allow different kinds of digital effects and processes - additive synthesis, delay, reverb, etc. I haven't yet decided which and how many of these I will implement but I mean for this to be the more work-intensive part of the project. 


**Stages to complete:**

1. Set up github

2. Order parts

3. Construct the arduino add-ons and get the hardware all running.

    a. Refresh my soldering skills

    b. Diagram the circuits involved; the tutorial does none of this and I would like 			to understand exactly how it's working since I'm following the tutorial relatively closely.

    c. Learn how to wire the circuits to include potentiometers in the way I want them.

4. Reformat SD card for FAT16 (FAT32 not as compatible, so I did FAT16.)

5. Code a basic sine wave in the arduino language

6. Construct wave tables and other effects in arduino

7. (Likely necessary) Optimize code to run in the 2kb of runtime memory available.

8. Consider rewriting in C to get better sample rates and optimization. 

9. Write/update wiki hosted on github

10. Make a video of all the kinds of synthesis I wrote.
