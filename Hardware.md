![273571144_519791976099664_134205474392693270_n](https://user-images.githubusercontent.com/45083577/153978214-5da840ba-9316-45a4-b5b6-5e5db6f0287d.png)

## Powering the circuit
Thats our circuit diagram. It is important to note that the SIM7000G could not be powered directly from the Arduino. The modules operation voltage is 3.5-4.3 Volts.

* 3.3 volts were not enough for SIM to turn on.
* 5 volts were above the threshold, as a result the module would reset permanently.

A LiPo 3.7 1000mAh battery was tested as per instructions. When the module is not powered directly by USB however, a specific sequence is required to turn the device on. The POWERKEY(K) needs to receive a HIGH-LOW-HIGH sequence.

This sequence was initially implemented by software with the Arduino, Arduino's LOW however is around 1 Volt, while SIM's LOW is around 0.5 Volt. TO overcome this limitation other methods were attempted.

* Mechanically providing the sequence with a switch.
* Dropping the voltage with a voltage divider.

Both methods failed, thus our final solution consists of serial connection between the module and Arduino and powering of the module from our computer via USB.

## Sensors
Two sensors were constructed.
* A weighing sensor.
* A pressure sensor.

For the weighing sensors two approaches were attempted. The first was to use two body load cells half bridges to construct a Wheatstone Bridge. The cells were taken from an old broken bathroom scale.
![image](https://user-images.githubusercontent.com/45083577/153979170-34d8668e-39de-4030-b297-7acbe9654ffd.png)
The result however were disappointing and the measurements were far from accurate, thus a different approach was tried. We used a strain gauge cell to build our scale.
![hx711_load_cell_wiring](https://user-images.githubusercontent.com/45083577/153979478-1a2edede-c0c4-4fab-9643-53aacb3f0686.png)

The results were much better, not perfectly accurate, but great considering we purchased the cheapest cell we could find

Both scales were amplified with the HX711 amplifier, while the scale's calibration was achieved with the corresponding Arduino Library

The pressure sensor was completely DIY, the idea was to construct a very sensitive push button, so that even light objects could trigger a HIGH voltage. The solution was to consider two aluminum foil leaves. When the two foils were in contact, the circuit would close and the output would be high, otherwise the circuit would be open and the voltage LOW.

An important thing to note is that due to the buttons cheap design, switch bouncing was a big issue, even though in an application level, the multi interrupt triggering had no effect, we managed to cure it by placing a small capacitor in parallel. Other debouncing approaches include software techniques .