# oregon.ino

## Introduction

oregon.ini is a modified version of the following:

[connectingStuff, Oregon Scientific v2.1 Emitter](http://www.connectingstuff.net/blog/encodage-protocoles-oregon-scientific-sur-arduino/)

Which is a module used to send temperatures using the oregon protocol.

## API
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

## Usage
Basic usage is initialize the pin using `void oregon_init(int pin)` in `void setup()`, and send oregon messages using `void oregon_send433(float temperature, byte ID)`

Example:

```C
void setup()
{
  oregon_init(3); //intitializes pin 3 to be used as data pin
}

void loop()
{
  // sends every temp between 30 and 59, using the ID 130, 
  // and waits 2 seconds in between 
  for(int i = 30; i < 60; i++){ 
    oregon_send433(i, 130); 
    delay(2000);
  }

}
```
