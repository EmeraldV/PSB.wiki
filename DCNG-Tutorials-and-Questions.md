### TUTORIAL 1 
## DC AND NETWORKING OVERVIEW 

1. Describe each of the components of a communication model. 
	Source: Where the data is generated from	
	Transmitter: converts the data into transmittable signals
	Transmission: Transfers the data from sender to recipient	
	Receiver: converts the signals back into data
	Destination: the end destination of the data


2. List the characteristics of a WAN and a LAN. 

 WAN(Wide Area Network) has a large geographical area, partly relies on common carrier circuits

 LAN(Local Area Network) has a smaller scope compared to WAN, typically found in buildings or small campuses. The data rates of LAN are much higher compared to WAN

3. State the reasons why standardized protocol architecture is required? Name two standards. 
Required for devices to communicate
Vendors have more marketable products
Customers can insist on standards based on equipment
Two Standards:
OSI Reference model:
Never lived up to early promises
	

	

4. What are the advantages of dividing the network into seven layers? 
Breaks network communication into smaller, simpler parts that are easier to develop
Facilitates standardisation of networks components to allow muliple-vendor development and support
Allows different types of network hardware and software to communicate with each other
Prevents changes in one layer from affecting the other layers, so that they can be developed more quickly







5. List the seven layers of OSI model, giving a brief description of each layer.
Application - 
Presentation - 
Session - 
Transport - 
Network - 
Data - 
Physical - 

6. What do the OSI and TCP/IP model have in common and what do they have in difference?
	Similarities: 
Have layers



7. Describe the physical and network access layers of the TCP/IP protocol architecture. 
	Physical: 
Physical interface between data transmission device and transmission medium or network, characteristics of transmission medium, signal levels, data rates
	Network Access:
Exchange of data between end system and network • Destination address provision • Invoking services like priority

8. List the characteristics of the User Datagram Protocol(UDP). 
Alternative to TCP is UDP

9. Briefly describe the four most commonly used protocols in the TCP/IP suite.
HTTP
FTP
BGP
SMTP 













### TUTORIAL 2 
## DATA TRANSMISSION 
1. Define the following terms: 
• Direct link: link between devices with no medium
• Point-to-point: like direct link, but only 2 devices share the link
• Multi-point: more than 2 devices sharing the link
• Simplex: transmission travels in one direction only
• Half duplex: transmission travels in both directions, however only one at a time
• Full duplex: transmission can simultaneously travel both directions

2. Compare analog signals with digital signals. 
	Analog signals’ intensity varies in a continuous fashion over time while digital signals maintains a constant level then changes to another constant level. 

3. Describe the characteristics of analog transmission. 
Transmitted without regard to content
May be analog or digital data
Attenuated(gets weaker) over distance
Can use amplifier to boost signal for longer distance, but it also amplifies noise which is a disadvantage

4. Describe the characteristics of digital transmission.
Concerned with content(binary)
Limited distance before attenuation, noise and other impairments
Repeaters used (Repeater receives signal, extracts bit pattern, retransmits, attenuation is overcome)
Noise is not amplified(advantage)

 5. What are the advantages of digital transmission? 
Using digital transmissions are cheaper and less susceptible to noise
Digital technology: low cost
Data Integrity
Capacity utilization: High bandwidth links economical, high degree of multiplexing easier with digital techniques
Security & privacy: encryption
Integration: can treat analog and digital similarly

6. What are transmission impairments? What are the causes? 
Signal received may be different from signal transmitted: 
Analog - degration of signal quality
Digital - bit error

Caused by:



7. Describe the 4 types of noise that impair transmission.
Thermal: Due to thermal
Intermodulation: Signals that are the sum and diff of original frequencies sharing a medium
Crosstalk: A signal from one line is picked up by another
Impulse: irregular spikes/pulses with high amplitudes over short durations of times

8. Given that the bandwidth is 8 Mbps and the number of discrete levels is 127, what is the 
maximum data rate? 
	C = 2Blog2(M)
	C = 2(8)log2(127)
	C = 111.8 Mbps ~ 112 Mbps

9. Given a channel bandwidth of 8Mbps and a signal-to-noise ratio of 0.75. Calculate the maximum channel capacity. 
	C = Blog2(1+SNR)
	C = (8)log2(1+0.75)
	C = 6.46 Mbps

10. Explain the factors you need to consider when designing transmission in a network. 
Bandwidth: Higher bandwidth gives higher data rate
Transmission impairments: Attenuation
Interference
Number of receivers: 
In guided media
More receivers makes more attenuation

11. State the characteristics of twisted pair, its Pros and Cons, and its applications.
Characteristics:
Twisted together
Usually installed into buildings during construction periods
Separately insulated

Pros:
Cheap
Easy to work with

Cons:
Short range



### TUTORIAL 3 
## SIGNAL ENCODING TECHNIQUES AND DIGITAL DATA COMMUNICATION TECHNIQUES 

1. Define the following terms. 
• Unipolar: All signal elements have same element 
• Polar: One logic state represented by positive voltage the other by negative voltage
• Data rate: Rate of data transmission in bits per second
• Duration or length of a bit: time taken for transmitter to ebit the bit

2. Show the NRZ-L, and NRZ-I encoding for the bit pattern 01001100011 

3. Show the Manchester, and Differential Manchester encoding for the bit pattern 01001100011 

4. Draw a simple pulse code modulation (PCM) block diagram. 

5. Distinguish between asynchronous and synchronous transmissions. 

6. Show how the binary code for the decimal digit 7 could be further coded to allow a single bit 
error to be corrected using an even Hamming code. The error check word, which includes the check digits, should have a length of 7 digits.  0110100

7. An even Hamming coded binary word was received as 0110101. Show how the error can be detected and corrected. What decimal digit was originally encoded? (Advanced topic)

8. Show how the message 1010111 can be encoded using the CRC with a divisor 1100? Show clearly how you determine when to stop the division.
	1010111100















TUTORIAL 4 DATA LINK CONTROL 

1. What is the purpose of flow control? State two flow control techniques. 
Ensure the sending entity does not overwhelm the receiving entity
Transmission time
Propagation time
	
Stop & wait
Sliding window

2. Consider a data communication link that uses a sliding window flow control with a window size of 5 and a 3-bit sequence number (0-7). Draw the sliding window when the sending station transmitted 5 frames (0, 1, 2, 3, 4), with acknowledgements for frames 0 and 1 received but error occurring in the acknowledgment of frame 2. 


3. Consider a data communication link with 8 frames to send that uses a stop-and-wait ARQ for error control. Draw the scenario where the sending station transmits 3 frames (0, 1, 2), with the receiving end receiving a corrupted frame 0 and the acknowledgment of frame 2 lost. 

4. Consider the above scenario in Question 3 given that the Go-Back-N is used instead. Assume a window size of 3. 

5. Consider the above scenario in Question 3 given that the selective-reject ARQ is used instead. Assume window size of 3.

### TUTORIAL 4
## DATA LINK CONTROL
1. What is the purpose of flow control? State two flow control techniques.
2. Consider a data communication link that uses a sliding window flow control with a
window size of 5 and a 3-bit sequence number (0-7). Draw the sliding window when the
sending station transmitted 5 frames (0, 1, 2, 3, 4), with acknowledgements for frames 0
and 1 received but error occurring in the acknowledgment of frame 2.
3. Consider a data communication link with 8 frames to send that uses a stop-and-wait
ARQ for error control. Draw the scenario where the sending station transmits 3 frames
(0, 1, 2), with the receiving end receiving a corrupted frame 0 and the acknowledgment
of frame 2 lost.
4. Consider the above scenario in Question 3 given that the Go-Back-N is used instead.
Assume a window size of 3.
5. Consider the above scenario in Question 3 given that the selective-reject ARQ is used
instead. Assume window size of 3.