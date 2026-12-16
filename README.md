# UAV Link Project

Building an end-to-end model of a UAV-to-ground datalink. On the PHY layer, I will write a QPSK modem in Python and validate its BER performance over an AWGN channel against theoretical curves. Then, I will build a link budget, including free-space path loss, receiver noise floor and radio horizon, to find the altitude-range envelope where the link closes. On the network side, I will use ns-3 to simulate a UAV relay network and will compare proactive (OLSR) and reactive (AODV) MANET routing under mobility, measuring packt deliver ratio and end-to-end latency. Then, I will integrate it end to end, rebuilding the modem as a GNU Radio flowgraph with a channel model (noise, frequency, offset, multipath), carry MAVLink telemetry from an ArduPilot SITL drone over it to QGroundControl, and compare the measured link-failure SNR against my link-budget prediction.

I am doing this project to learn more about communications and what it may be like to work as a Communications Engineer.

## Milestone 1: QPSK modulator/demodulator and BER curve

**How it works:**
1. Generate random bits and group them into pairs (2 bits per QPSK symbol).
2. Map each pair to a Gray-coded, equal-energy constellation point.
3. Add complex Gaussian noise scaled from Eb/N0 (AWGN channel).
4. Demodulate by checking which quadrant each received symbol lands in.
5. Count bit errors and sweep Eb/N0 from 0 to 10 dB.
6. Compare simulated BER with the theoretical curve.

### Part 1: Clean constellation

![Clean QPSK constellation](milestone1-qpsk/constellation.png)

Random bits are grouped into pairs, and each pair is mapped to one of four complex points. The first bit sets the real part (I) and the second bit sets the imaginary part (Q), using 0 → +1 and 1 → −1.

**Why are all four points the same distance from the center?**
All four points are the same distance from the center because the transmitter has a fixed power budget. If one point were farther from the center, it would use more power, so the other three points would have to move closer to the center. That puts them closer to the quadrant lines, so the noise is more likely to push them into the wrong quadrant. The receiver decides which bits were sent based on the quadrant the signal lands in, so landing in the wrong quadrant means receiving the wrong bits. Wrong bits mean corrupted data (for a UAV, that could be a bad command or bad telemetry) so the goal is to keep the bit error rate as low as possible.

**Why Gray coding?**
Gray coding assigns bit labels so that any two neighboring points differ by only one bit. Noise usually pushes a symbol into a neighboring quadrant, because reaching the diagonal one takes a much harder push. With Gray coding, that common mistake (landing in a neighboring quadrant) causes only 1 bit error instead of 2.

### Part 2: BER curve

![QPSK BER curve](milestone1-qpsk/ber_curve.png)

**What does the plot show?**
The dots show the simulated bit error rate while the line shows the theoretical bit error rate over an increasing Eb/N0. With a higher Eb/N0, each bit stands out more clearly from the noise, so there are fewer errors. From 0 to 8 dB, the simulated BER is closely aligned with the theoretical BER.

**Why does the agreement matter?**
This agreement matters because it shows that we are close to the same number of bit errors as the theoretical number. Since the simulation never used the theoretical formula, this confirms that the bit mapping, noise scaling and demodulator are working correctly.

**Why do the 9-10 dB points drift from the line?**
At 9-10 dB, the simulated BER drifts away from the theoretical BER because the bit error rate is so low. Even with 1,000,000 bits sent, only about 8 errors were counted at 10 dB. With so few errors, a few extra or missing by chance changes the BER a lot (8 vs. 4 errors is double), which shows up as the deviation in the graph.

**References:** PySDR (pysdr.org), chapters 1 (Introduction), 2 (Frequency Domain), 3 (IQ Sampling), 4 (Digital Modulation) and 10 (Noise and Random Variables).