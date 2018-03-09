# Teardown and mechanical fixes

## Ripped apart
![ripped apart](images/full_scale/P2020004.JPG)
## Professional lamp holders
![holding lamps](images/full_scale/P2020005.JPG)
## Where the fan was
![fan space](images/full_scale/P2020007.JPG)

# Improvements

## Earth connection to the bottom part of the housing
![earth](images/full_scale/P2020009.JPG)

## And the back (fan still inside the housing here)
![holding lamps](images/full_scale/P2020011.JPG)

## Drawer window fix
![Drawer window](images/full_scale/P2020013.JPG)

## The internal fan control and a connector for the secondary heater
![PCB bottom](images/full_scale/P3080015.JPG)

## Secondary heater (and all other fixes)
The heatsink is slanted on purpose, to improve its distance to mains line!
These fixes are done her:
* removed trim potentiometers -> replaced by fixed value (selected 0.1%) resistors (gain=222.2)
* replaced TLC27L2 with OPA2333
* turned TC connector
* CJ compensation DS18B20 (face down on the PCB)
* secondary heater PWM taken from P0.7, 5V and GND taken from empty connector pins next to the TC connector.
* 1-wire rewired to P0.5, pin 29 (the picture shows a short to pin 28 which is not too problematic but was fixed later)
* Inverter (74hc04) removed and replaced by 2 NMOS Fets, driving resistors changed
* MOC3021 replaced with MOC3083 (on sockets)
* R16 removed and shorted
Not visible here is the isolating spacer between the bottom heatsink (replaced with a larger one) and the top heatsink (the original one). It holds the new PCB in place.

![PCB front](images/full_scale/P3080017.JPG)

### from the side
All opto-couplers on sockets and replaced by MOC3083.
![PCB side](images/full_scale/P3080020.JPG)

## Air straightener
.. it's cardboard, but it's not too hot back there.
![Air straightener](images/full_scale/P3080022.JPG)

### Put the fan outside
.. Cable feedthrough not installed yet.
![fan outside](images/full_scale/P3080023.JPG)

### The straightener where it belongs
![Straightener mounted](images/full_scale/P3080024.JPG)
