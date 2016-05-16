#oregon.ini

##Introduction

oregon.ini is a modified version of the following:

[connectingStuff, Oregon Scientific v2.1 Emitter](http://www.connectingstuff.net/blog/encodage-protocoles-oregon-scientific-sur-arduino/)

##API
oregon.ini contains two function that will suffice to send temperatures to the tellstick:

```C
void oregon_init(int pin)
```

which initializes the pinnumber `pin` to be used as data pin for oregon.

And:
```C
void oregon_send433(float temperature, byte ID)
```
which sends the temperature `temperature`, using the unit identity `ID`, which will be grabbed by the tellstick
