Robot like sculpture, the centerpiece and objective of the whole show. The sculpture will not be quite a robot, but will exhibit some robotic characteristics. It will contain the bacteria in the form of fuel cells, some kind of senses and some kind of internal world representing its emotions and thoughts. It will also need a external power supply, since the bacteria will not be able to power it.

## Fuel cell
This is the [[Microbial fuel cell]], perhaps with different kind of sensor setup - everything is not necessarily needed for this one that is being used rather than just displayed.

## Senses

### Vision
Could IR distance sensor: Sharp's  [GP2Y0A710K0F][sharp] appears to be ok. Or Ultrasonic Module like [SR04][ultrasonic]. Or then [HC-SR501][sr501] infra red sensor?

[sharp]: http://www.sharp-world.com/products/device/lineup/data/pdf/datasheet/gp2y0a710k_e.pdf
[ultrasonic]: http://www.micropik.com/PDF/HCSR04.pdf
[sr501]: https://www.mpja.com/download/31227sc.pdf

### Touch
The sense of touch could work by using horse's carbon fibre skin as an antenna for capacitive proximity sensor. This is done by coupling field effect transistor's gate to electric field of nearby objects (such as human body). This effect was found in [Theremin World forums][theremin-world], originally presented by [SimpleTronic][simpletronic] Youtube video.

Otherwise, body and the contact can form a capacitor of some oscillating circuit. Here is an [example of such circuit][tone-detector] using a ne567 tone detector chip. However, that chip seems to be a bit difficult to find.

Or just closing the circuit with a hand? Then it is not proximity related, but a sense of touch really.

[theremin-world]: http://www.thereminworld.com/Forums/T/31360/strange-proximity-sensing-circuit
[simpletronic]: https://www.youtube.com/watch?v=HwC6EHah9xI
[tone-detector]: http://www.circuitstoday.com/proximity-detector-circuit

## Emotions
The [rat brain chip][rat-brain]? Readings from the fuel cell? Measurement of single power pulse from the fuel cells?

[rat-brain]: http://singularityhub.com/2010/10/06/videos-of-robot-controlled-by-rat-brain-amazing-technology-still-moving-forward/

## Actuators
All four legs of the horse will be run with only a single motor. The motor is an asynchronous ac motor. The speed is controlled with [M200-012-00042][m200] inverter.

[m200]: http://www.emersonindustrial.com/en-EN/documentcenter/ControlTechniques/Brochures/M200-Brochure-en.pdf

Another idea: Scrap a washing machine and use its parts?? Perhaps also gearbox components can be acquired from a repair service?

If it would really have robotic qualities, perhaps a dc motor (with a [worm drive][worm-drive]?) would work better. Then there could be a proper servo control or movements.

[worm-drive]: https://en.wikipedia.org/wiki/Worm_drive

In case a servo system is pursued, the speed control could be one of the following:

1. Armature back-emf based control (see the earlier project [armature-emf-control][armature] for an existing implementation).
2. Tachometer, probably not too difficult construct.
3. Some kind of measurement of steps taken.

[armature]: https://github.com/oturpe/armature-emf-control

Another idea: use pneumatic artificial muscles. They might be lighter.

The best amount of actuators would be four, one of each leg. But it should be first checked what the horse's frame can support.