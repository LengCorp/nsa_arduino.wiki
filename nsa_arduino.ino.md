# nsa_arduino.ino

## Introduction
This is the main file of the project only containing `void setup()` and `void loop()` from the arduino api.

## What happens here

### Setup
The setup function intitializes the [oregon module](https://github.com/LengCorp/nsa_arduino/wiki/oregon.ini), 
and the [alarm module](https://github.com/LengCorp/nsa_arduino/wiki/alarm.ino).

Currently, the code looks as follows:

```C
void setup()
{
  
  oregon_init(TX_PIN);
  
  Serial.begin(9600);
  Serial.println("\nNSA UNO v. 1.0");
 
  alarm_start(ALARM_PIN);
}
```

### The loop
The arduino unit is supposed to, every 4 seconds, check if the sensor module has been triggered, and if has not it will transmit the temperature 90 degrees through the oregon, and if it has been triggered it will send -27 degrees.

Like so:

![A jsp diagram of the procedure](http://i.imgur.com/pRcxoHN.jpg)

Here is the code:
```c
void loop()
{ 
  if (alarm_triggered()){
    alarm_reset();
    oregon_send433(TRIGGER_TEMP, 0xBB);
  } else {
    oregon_send433(IS_ON_TEMP, 0xBB);
  }
  
  delay(4000);
}
```
