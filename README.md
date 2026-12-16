# UAV Link Project

Building an end-to-end model of a UAV-to-ground datalink. On the PHY layer, I will write a QPSK modem in Python and validate its BER performance over an AWGN channel against
theoretical curves. Then, I will build a link budget, including free-space path loss, receiver noise floor and radio horizon, to find the altitude-range envelope
where the link closes. On the network side, I will use ns-3 to simulate a UAV relay network and will compare proactive (OLSR) and reactive (AODV) MANET routing under mobility,
measuring packt deliver ratio and end-to-end latency. Then, I will integrate it end to end, rebuilding the modem as a GNU Radio flowgraph with a channel model (noise, frequency,
offset, multipath), carry MAVLink telemetry from an ArduPilot SITL drone over it to QGroundControl, and compare the measured link-failure SNR against my link-budget prediction.

I am doing this project to learn more about communications and what it may be like to work as a Communications Engineer.

## Milestone 1: QPSK

### Part 1: Clean constellation

![Clean QPSK constellation](constellation.png)

Random bits are grouped into pairs, and each pair is mapped to one of
four complex points. The first bit sets the real part (I) and the second
bit sets the imaginary part (Q), using 0 → +1 and 1 → −1.

**Why are all four points the same distance from the center?**
All four points are the same distance from the center because the transmitter has a fixed power budget. If one point were farther from the center, it would use more power, so
the other three points would have to move closer to the center. That puts them closer to the quadrant lines, so the noise is more likely to push them into the wrong quadrant.
The receiver decides which bits were sent based on the quadrant the signal lands in, so landing in the wrong quadrant means receiving the wrong bits. Wrong bits mean corrupted data
(for a UAV, that could be a bad command or bad telemetry) so the goal is to keep the bit error rate as low as possible.

**Why Gray coding?**
Gray coding assigns bit labels so that any two neighboring points differ by only one bit. Noise usually pushes a symbol into a neighboring quadrant, because reaching the diagonal
one takes a much harder push. With Gray coding, that common mistake (landing in a neighboring quadrant) causes only 1 bit error instead of 2.
