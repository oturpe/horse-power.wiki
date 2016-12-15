Robot like sculpture, the centerpiece and objective of the whole show. The sculpture will not be quite a robot, but will exhibit some robotic characteristics. It will contain the bacteria in the form of fuel cells, some kind of senses and some kind of internal world representing its emotions and thoughts. It will also need a external power supply, since the bacteria will not be able to power it.

## Fuel cell
This is the [[Microbial fuel cell]], perhaps with different kind of sensor setup - everything is not necessarily needed for this one that is being used rather than just displayed.

## Senses

### Vision
Horse has two kinds of vision, ultrasound and infrared motion sensor. For these sensor modules [SR04][ultrasonic] and [Adafruit pir sensor][adafruit-pir] are used. As the horse has symmetrical forward and backward movement, identical sensors are set up for both directions. A single infrared sensor has a very wide angle and range, only one sensor is needed for a direction. Motion sensors have a narrow angle, so three are used for a direction: one on each leg to spot obstacles on floor level, and one higher up to stop people and possible obstacles that do not extend to floor. The triggers of all three sensors are hooked together, so that all fire on the same instant. The same goes for echo pins. Here diodes are used to perform logical OR, so that the first sensor to respond determines the distance as reported to control program.

The pir sensor's _Time_ trimmer is set to minimum position. Otherwise it for some reasons almost never releases the output. The length of time the signal stays up does not matter in this case, since the signal is read by avr pin change interrupt that listens to rising edge on the pin sensor output pin.

[ultrasonic]: http://www.micropik.com/PDF/HCSR04.pdf
[adafruit-pir]: https://www.mpja.com/download/31227sc.pdf

### Touch
The sense of touch could work by using horse's carbon fibre skin as an antenna for capacitive proximity sensor. This is done by pulling an output in in the microcontroller high and reading the value through resistor-capacitor network. Skin is added in parallel with the capacitor, coupling capacitively with nearby human body. The time needed for propagation is measured, allowing touch detection. Signal from a single output is sent to four separate inputs, allowing the horse to sense four different parts of its body. This system was inspired by Arduino [Capacitive sensing library][cap-sense].

[cap-sense]: http://playground.arduino.cc/Main/CapacitiveSensor?from=Main.CapSense

## Emotions
It seems that the condition of bacteria will be the horse's emotions. How exactly?

The [rat brain chip][rat-brain]? Readings from the fuel cell? Measurement of single power pulse from the fuel cells?

[rat-brain]: http://singularityhub.com/2010/10/06/videos-of-robot-controlled-by-rat-brain-amazing-technology-still-moving-forward/

## Actuators
All four legs of the horse will be run with only a single motor. The motor is asynchronous ac motor [BN71A4B14][motor] with [VF49 P60/1][vf49] worm drive gearbox, both from Bonfiglioli. According to catalogue, this arrangement gives 0.25 kW of power and torque of 55 Nm with speed of rotation being about 20 rounds per minute. Additionally there will be a belt drive that provides additional 1:3 reduction, giving final speed of 6.7 rounds per minute. The motor is wired in delta configuration as it will be ran from 230 V supply.

The motor is controlled by [M200-012-00042][m200] inverter. This will allow fine tuning the speed of rotation, as well as changing the direction and allowing running the three phase motor from single phase supply. The inverter is connected to a microcontroller through its analog and digital i/o terminals, allowing control of actuators based on senses and emotions.

[motor]: http://www.bonfiglioli.com/en/industrial/products/electric-motors/synchronous-and-asynchronousac-ac-motors/product/bn-ac-motors/
[vf49]: http://www.bonfiglioli.com/en/industrial/products/gearmotors-gearboxes/worm-gear-motors/product/vfw-universal-worm-gear-motor/
[m200]: http://www.emersonindustrial.com/en-EN/documentcenter/ControlTechniques/Brochures/M200-Brochure-en.pdf

The inverter's parameters are set as follows:

Parameter | Value  | Description
----------| -------| -----------------------
00.001    | 0      | Minimum speed (Hz)
00.002    | 50     | Maximum speed (Hz)
00.003    | 5.0    | Acceleration speed (s)
00.004    | 10.0   | Decelaration speed (s)
00.005    | AV     | Drive configuration
00.006    | 1.35   | Motor rated current (A)
00.007    | 1380.0 | Motor rated speed (rpm)
00.008    | 230    | Motor rated voltage (V)
00.009    | 0.73   | Motor rated cos φ
00.010    | ALL    | Parameter access 
07.008    | 2.20  | Analog input scaling to go from Arduino's 0 ... 5 V signal to inverter's 0 ... 10 V, with a little extra to take into account the possibility of some losses in the path
