# Project Description:
The initial prompt for this project was to design and implement a complex digital design on the DE2-115 FPGA. In this project, we chose to research and use the audio chip on the FPGA to get an audio input that we could then use to produce an output. We used the mic-in and the microphone on a PC to get an audio input, and then decided to use the green LEDs on the board to output the number of claps that occur in the audio. 

# Background:


# Design Description:
We implemented two main modules of our own in this project, Magnitude.v and clapCounter.v. 
### Magnitude.v: 
In this module, we analyzed the average audio input from the FFTVisualisator(variable name fftInDataAbs in our top module) to determine if the max volume of the audio would turn on the final red LED, therefore being loud enough to constitute a clap to be counted. 
### LEDcountOnv:
In this module, 
### clapCounter.v
In this moduke, 

# Results:
The results of our project were unfortunately a bit inconsistent. When we demonstrated the project in-person, it worked well, but when we went to record a video for this page at a later time, it was not working the same. The less functional demonstration was recorded and is shown below. 

# Conclusion:


# Citations: 
