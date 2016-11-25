Two kind of tests were performed.
The 1st one only requires to tire pins D13 and D2 together, and to load the version of the sketch with the following statement ...:

<code> #define selfTest </code>

... uncommented.

The data sent byt the Jitter-Meter is then collected by the Serial Monitor of the arduino IDE.
A cut and past into Excel permits to process it.
First, the hexadecimal data is converted into decimal and scaled to milliseconds (dividing the decimal value in µs by 1000).
Last, the cycles periods are computed by differentiating the successive times.
The result of the self-tets is depicted by the following plot:

<p align="center">
<img src=https://raw.githubusercontent.com/Art-ut-Kia/JitterMeter/master/WikiIllustrations/SelfTest.png>
</p>

It can be observed that the jitter is as low as +/-12µs (peak values).
The average value is 10.0000001 ms (supposed to be 10ms by design). Therefore the error appears to be as low as 0.001PPM (part per million). Such an accurate value is far better than any crystal. It is meaningless however, since this is the same arduino clock that generates th signal and measures it.