##Basics
This file handles the magnet sensor, and the "alarm"-part of the program.

It contains three functions:

```C
void alarm_start(const int pin)
```
```C
int alarm_triggered()
```

```C
void alarm_reset()
```

##alarm_start
`alarm_start(const int pin)` binds the pin `const int pin` to the alarm unit, which is the pin used to check if the magnet sensor has been triggered. It actually binds a RISING-interrupt to that pin (our magnet sensor returns HIGH when their is no magnet field), which means the alarm is only triggered when it goes from closed to open.

##alarm_reset()
resets the alarm to an unbroken state. alarm_triggered will always be true if this function is not called in between.

##alarm_triggered()
returns 1 if the magnet field has been broken since the last time `void alarm_reset()` has been called.
Otherwise it returns 0.