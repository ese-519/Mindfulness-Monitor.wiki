![](https://paste.pics/9d1cec2ba54a70f8fdd4627de37cf99d)Welcome to the Mindfulness-Monitor wiki!

The Mindfulness Monitor was a project that focused on a creating a device to identify progressively deeper levels of mindfulness compared to a wearer's baseline; produce a stimulus/stimuli to notify the user/wearer; and introduce reinforcing feedback to elicit a response. Similar to most device development processes, there were some setbacks and challenges we encountered. As is typical, some were unavoidable, while others could have been prevented. For some guidance on a few issues that could be bypassed, this document provides explanation and steps for both the hardware and software portions of the project.
One of the most challenging parts of the hardware setup was retrieving ECG data. As mentioned in the blog posts for this project, a soldered circuit board was designed for retrieving ECG data (Figure 1). This included an alternative board using an ECG breakout board (AD8232) due to the original circuit being too sensitive (Figure 2). It is important to note that due to time being a large constraint, the device demo was all done using the breakout board design.

![](https://i.paste.pics/4CECQ.png)

Figure 1: ECG circuit board

![](https://i.paste.pics/4C3D6.png)

Figure 2: Packaged ECG breakout board circuit board on top of Raspberry Pi

Design for the ECG board was done after research and consulting our customer, Dr. Gooneratne, and TA mentor, Chris, in order to figure out the best approach for this. Other designs suggested by other tutorials were also made on a breadboard to test which basic design would yield the best results. Electrodes straight from the body to the oscilloscope were tested to see what sort of signal was output from the commercially available electrodes and standard stereo jack, which was used to easily connect to the breadboard. This step was important in discerning if the electrode leads used were appropriate and how much amplification would be needed. A raw signal between the estimated values of 1 to 10 mV was seen on the oscilloscope.
This led to needing amplification and noise filtering circuit to get an output of around 100mV for the Raspberry Pi and code to read. As seen in the circuit diagram of the ECG signal provided on the blog posts, the initial differential amplifier was found to have about 100 as the gain. Please note all resistors were used based on availability in lab. Notch and band pass filters were then used to remove noise present in the raw ECG value. Setup for the filters were used from documentation online, but tested with different values to yield the best results. Resistor values of 1.67k, 424.4k, and 1.647k were used in the notch filter instead of the 1.658k, 424.4k, and 1.65 k respectively with two 100nF capacitors in parallel instead of one 200nF capacitor. The band pass filter used 18.81k, 26.7k, and 318.3k resistor values. A non-inverting operational amplifier was at the end of the circuit to adjust the final output of the signal as needed by the Raspberry Pi. There calculated gain of 5 such that two potentiometers were placed in order to fine-tune the signal. 
As previously mentioned, there was also a design using a commercially available breakout board. This incorporated an ADC, which was used to convert the incoming analog signals and input into the Raspberry Pi for processing. All inputs were made to be modular for ease of testing, and redesigned on to a smaller, soldered circuit board. (Figure 3) A 10k resistor was used in series with a conductive rubber band (respiratory belt described in the blog posts) to create a voltage divider for respiratory rate signals into the ADC. A switch was also designed in order to switch from using the original ECG circuit design and breakout board depending on want of the user. 

![](https://i.paste.pics/4CECL.png)

Figure 3. Soldered circuit board with ADC and modular inputs

While the original ECG circuit was tested and proved to work multiple times, this was not reliable in yielding a strong enough signal due to its sensitivity. Additionally, all parts required 15V of power not including the Raspberry Pi. The breakout board design, made allowances for a smaller overall design in addition to being powered straight off the Raspberry Pi eliminating the need for an external power source. If anything were to change on the original ECG circuit, it would be to go straight from an amplifier and filter noise via software (digital signal processing). 

The main idea is to separate the stage of designing the software pipeline. 
The best scenario is the have one processing streaming the data continuously and in the meantime, have different processor to handle the data processing and result displaying.
 The entire structure should be isolated and maintain some functionality if one higher level part goes wrong and it would also be a lot easier for engineers to debug. Numpy is our first choice for data processing as it is powerful and robust as a python library. 

![](https://i.paste.pics/4C78A.png)

Figure 4. Closed loop system design

The first thing to understand is to enable low cost inter process communication. As a rule of thumb there are generally three ways to do inter-processing communication (IPC) share memory, sockets and pipes. Each one has its own preferred environment. For personal preferences, the memory mapping is chosen because it has better performance which transmitting large data and could be used across platform. Using share memory would require the build-in python mmap module and the documentation is well written on python official documentation. 

The second part is to pick up the signal and process the signal, as the signal is very noise as the hardware filter is broken and the only few solutions left to calibrate the signal. Two stages of filter are designed – the bandpass filter and the smoothing filter which are both achieved using Scipy-signal package. 

![](https://i.paste.pics/4C787.png)

Figure 5. Part of data processing code for reference

The third part is to design the main functionality based on the request of our client. The criteria are hardcoded and the program should only be allowed to jump into next stage till each stage condition is satisfied. To reduce the noise, the first 30 seconds data is abandoned and the stage baseline has been settled when the previous stage transition condition satisfied. The movement signal is very hard to calibrate thus it is not taken into consideration. The ECG signal is pretty clean and is relatively easy to measure the peaks inside interval. The respiratory signal is relatively noisy and it is hard to find the peak. One probable solution is to decrease the sampling frequency which might help to smooth the signal but our team lacks time to detail the process. 

The last part is to design the visual feedback system. In this part, the pygame package is used to integrate with the incoming data. The color is displayed based on the decision data coming from the main functionality pipeline. The value will get updated every time the new states kicks in. The color change is mapped into a region of 1D heat value and mapped back to RGB values. Though the color changing is not smooth, a good idea is to improve the time for each color changing stage. 

Due to the limitation of time and human power, there are still tons of parts missing and hence there are still plenty of things could be achieved in the future. The blocking part of share memory is not designed as there is no need for high concurrency right now (But would still take into consideration in the future for high performance).  The data is saved into Numpy array on the disk which might now be the best solution. (Either a small local database or cloud is better option). Besides, it also brings the consideration whether it is possible just fork one process and pass the data which could be easier to manage and handle instead of going towards multi-processing. After all every software design is based on the measurements of cost and gain. 

In general, the problems we faced were dealt with accordingly. Due to a short amount of time to complete this project as a whole, there is a lot of room for improvement.

Please refer to these websites for more references.
Blog website: http://www.evanjdesign.com/
DevPost website: https://devpost.com/software/mindfulness-monitor-1qhv4j