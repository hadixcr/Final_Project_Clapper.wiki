# Project Description:
The initial prompt for this project was to design and implement a complex digital design on the Altera DE2-115 FPGA. In this project, we chose to research and use the audio chip on the FPGA to get an audio input that we could then use to produce an output. We used the mic-in connected to the microphone on a PC to get an audio input, and then used the red LEDs on the board to demonstrate the volume of the real time audio input by lighting up more as the sound got louder. We then decided to use the green LEDs on the board to output the number of claps that are detected in the audio. 

# Design Description:
In addition to our top level module, which is primarily used for the instantiation of other modules and the creation of variables, we implemented two main modules of our own in this project, clapCounter.v and LEDcountOn.v. This module also implements the all sound input elements of the original skeleton we used as a base in our project.

### _clapCounter.v_
This was the module we used to count the number of claps to send to the LEDcountOn module. If the last red LED light was turned on, which we determined using the final bit value of the 15 bit fftInDataAbs variable. The 15th bit would turn on the last red light, which led us to believe it was the max amplitude of the sound. When it was determined that the clap was sufficiently loud, a clap was counted using the 4 bit count variable. When the program is reconfigured/reset, the counter is set to 0 and the respective variables and outputs are updated.

### _LEDcountOn.v_
We created this module in a similar manner to a seven segment module. We had a case statement, and each case was dependent on the number of claps that had been counted in the clapCounter module. Based on this value, we would turn on the same number of green LED lights going from right to left. When the LEDs ran out, we have a default case that sets them all to be turned on until the program is reconfigured/reset.

# Results:
The results of our project were unfortunately a bit inconsistent. When we demonstrated the project in-person, it worked well, but when we went to record a video for this page at a later time, it was not working the same. The less functional demonstration was recorded and is shown below. Getting any output at all was an achievement as there was a lot of trial and error, with hours of testing leading to discarded code and ideas.
[ECE 287 Final Demonstration](https://youtu.be/p4Gl2RG7Vv0)

We have also included below a diagram of the FPGA to show which aspects were used in our design.
![ECE287_FPGADiagram](https://github.com/hadixcr/Final_Project_Clapper/assets/150840380/622a3128-7463-49f1-a96e-d457d33cd72f)


# Stages of Design
As we worked on our project, we went through many different iterations of designs and ideas. Initially, we intended to implement our own microphone input, but that proved to be very challenging, with hours of research leading to not much progress. Once we found a skeleton to implement our microphone, with an added bonus of a sound display, we attempted to save our audio to a memory, create a way to record audio into the memory, and then use sound analysis. This also led to many scrapped files and designs as we realized we did not have the time to implement everything we wanted as we started our design over again and again. 

After we decided on a real-time sound analysis, we decided to try to display what the count was onto the VGA using text. Again, due to the amount of time used for other aspects of the project, the implementation of the display was simplified to the lights on the board. The initial project skeleton implemented all of the LEDs on the board to display the sound, but we shifted it so that the sound would only display through the red LEDs, leaving the green ones free to use as our counter display.

# Improvements
There were various aspects of this project that could be improved in the future. The most obvious issue that needs to be solves is that we need to determine the cause of the issue with displaying the correct number of green lights to the FPGA. It is possible that this is an issue with the way we determine when the final red LED is on and increment the counter. 

Secondly, it could be beneficial to create a memory to store the audio in order to allow us to be capable of making more adjustments to it and making the project more complex. Another addition would be changing the display of the amount of counts, implementing either the VGA or the LCD screen built into the FPGA.

# Conclusion:
This project uses the microphone input capabilities of the Altera DE2-115 FPGA to take a sound input and analyzes it. The analysis determines if the sound going into the FPGA is a clap, counts the clap into an internal counter, and uses the built-in green LEDs to display the number of claps in the audio input.

# Citations: 
* FFTVisualisator to receive audio input and produce red LED output - https://github.com/Goshik92/FFTVisualizer
* Youtube video of clapping to test counting, sound analysis, and sound input capabilities - https://www.youtube.com/watch?v=DRgpNN9MPVU&ab_channel=SoundeffectsforYOU