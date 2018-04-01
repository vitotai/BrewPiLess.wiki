This wiki discusses temperature correction of iSpindel and the values to calibrate it.

To be clarified, the meaning of **calibration** of iSpindel is _deriving a formula_ which can be used to calculate **specific gravity** from the _**tilt**_ value. To derive the formula, multiple set of _**tilt**_ and _**specific gravity reading**_ vectors are used. 

The definition of **specific gravity** is the density of the liquid compared to water. A common tool to measure specific gravity is the hydrometer. The hydrometers are usually calibrated to 20&deg;C(68&deg;F) or 15&deg;C(60&deg;F), and temperature correction is necessary if the temperature of the liquid, wort or beer, is not equal to the calibrating temperature of that specific hydrometer.

Some people used to use plato instead of gravity and provide plato readings maybe from a refractometer, which might have some issues. The reason is that _**the working principle of iSpindel is exactly the same as the hydrometer**_, which measures the density of liquid instead of sugar content in it.

For example, 10&deg; Plato is converted to 1.0400 specific gravity. If the wort is heated or cooled, the plato readings will be the same while the specific gravity readings will not. All specific gravity readings will equal to 1.0400 after temperature correction if no water loss or added. It is simply because the density of the wort changes while the ratio of sugar to water of the wort doesn't.

Take this example further. If a hydrometer calibrated at 20&deg;C(68&deg;F) is used to measure wort of 10&deg; Plato, the readings will be
* 1.027 @ 60&deg;C
* 1.035 @ 40&deg;C
* 1.040 @ 20&deg;C
* 1.041 @ 4&deg;C

Will the tilt values in these wort the same? Obviously, the answer is no. The tilt value reflects the floating force which is related to the _**density**_ of the liquid.
Assuming there exists a perfect formula simple polynomial f(x) that can covert tilt values into specific gravity readings,
f(x)=ax^3+ bx^2+ cx +d .
Let tilt values be
* 1.027 @ 60&deg;C tilt: 21
* 1.035 @ 40&deg;C tilt: 30
* 1.040 @ 20&deg;C tilt: 40
* 1.041 @ 4&deg;C  tilt: 45

We will be able to derive the values of a, b, c, and d by using the 4 pairs of data, 
(1.027, 21),
(1.035, 30),
(1.040, 40),
(1.041, 50),

This is a extreme example. Usually we use different wort of different specific gravities under roughly the same temperature, usually around 20&deg;C/68&deg;F. Therefore, using plato instead of specific gravity works fine as well. Moreover, the fermentation temperature is usually kept in a range as small as possible, which misleads us not to consider temperature correction. **The effect of ignoring temperature correction will show up when the beer is cold crashed** after end of fermentation, when the specific gravity should not change but iSpindel reports rise of specific gravity because the density of beer rises when the temperature is lowered.


Short summary: the iSpindel works in the same way as the hydrometer. The best we can get is having a formula that convert tilt values into the exact readings of a hydrometer. The readings of hydrometers must be corrected , so do the results from iSpindel.

The simplest way to calibrate a iSpindel is using the readings of a specific hydrometer without temperature correction in the same wort. Moreover, the result of iSpindel should be corrected according to temperature it is in.

Taking the above description into consideration, including temperature corrected results of iSpindel, the "brew and calibrate" feature of BrewPiLess should be done in this way.
* The specific gravity of water is not necessarily 1.0, so The reading of the hydrometer in the same water should be entered.
* If the temperatures of beer measured by iSpindel and hydrometer differ, the readings used to derive the formula should be corrected to the temperature of iSpindel.
    * The OG might be measured before the wort is cooled to pitching temperature.
    * During fermentation, the beer should be measured as quick as possible so that the temperature won't change a lot and the effect of bubbles might be included. De-gasing the beer might not be a good idea.
    * Usually, brewers care about specific gravity, not the reading of a hydrometer. Therefore, specific gravities will be record and BPL will corrected it before use.