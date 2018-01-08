* NodeMcu 1.0 Board or D1 mini
* Relay Board, two way recommended.
* Two DS18B20 sensors
* 4.7K resistor.
* [Optional] 20×4 I2C LCD
* Power supply to ESP8266. (I use a USB adapter) 1.5+A is recommended. 
* Power cable, sockets, project box, and etc.

![](https://github.com/vitotai/BrewPiLess/blob/master/img/BPL_simple.jpg?raw=true)

This the simplest setup which mixes 5v and 3.3v circuits. It might not be avoid peace, but it works. I have been using this for more than one year. Some additional note:
* Some relay modules might not work under 3.3v. All of mine work, though.
* Some DS18B20 waterproof sensors, especiallly from Amazon, support only parasite power mode. The sensors run in Parasite mode are not stable, so BrewPi, hence BrewPiLess, doesn’t support parasitic power mode. The sensors can be detected by other sketches, but BrewPi(less) won't recognize them.