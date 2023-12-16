# Project Description:
The initial prompt for this project was to design and implement a complex digital design on the DE2-115 FPGA. In this project, we chose to research and use the audio chip on the FPGA to get an audio input that we could then use to produce an output. We used the mic-in connected to the microphone on a PC to get an audio input, and then used the red LEDs on the board to demonstrate the volume of the real time audio input by lighting up more as the sound got louder. We then decided to use the green LEDs on the board to output the number of claps that are detected in the audio. 

# Design Description:
In addition to our top level module, which is primarily used for the instantiation of other modules and the creation of variables, we implemented two main modules of our own in this project, clapCounter.v and LEDcountOn.v. 

### clapCounter.v
This was the module we used to count the number of claps to sendto the LEDcountOn module. If the last red LED light was turned on, which we determined using the fftInDataAbs variable, then it was determined that the clap was sufficiently loud, then a clap was counted using the count variable. 

### LEDcountOnv:
We created this module in a similar manner to a seven segment module. We had a case statement, and each case was dependent on the number of claps that had been counted in the clapCounter module. Based on this value, we would turn on the same number of green LED lights going from right to left. 

# Results:
The results of our project were unfortunately a bit inconsistent. When we demonstrated the project in-person, it worked well, but when we went to record a video for this page at a later time, it was not working the same. The less functional demonstration was recorded and is shown below. 



# Improvements
There were various aspects of this project that could be improved in the future. The most obvious issue that needs to be solves is that we need to determine the cause of the issue with displaying the correct number of green lights to the FPGA. It is possible that this is an issue with the way we determine when the final red LED is on and increment the counter. Secondly, it could be beneficial to create a memory to store the audio in order to allow us to be capable of making more adjustments to it and making the project more complex. 

# Conclusion:
This project created an audio processor that displayed both the input number of claps from the audio and the volume of the audio input to the FPGA. 

# Citations: 
FFTVisualisator to receive audio input and produce red LED output - https://github.com/Goshik92/FFTVisualizer 