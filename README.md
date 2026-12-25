# Sensor-and-actuator
# Automatic Light Control using LDR and Arduino

An LED that switches on or off based on the light level.

## Components
- Arduino
- LDR (light sensor)
- LED

## Connections
- LDR analog output: A0
- LED: pin 9

## How it works
The Arduino reads the sensor every 0.5 seconds and prints the value
to the Serial Monitor. If the value is above 500, the LED turns on.
Otherwise, it turns off.

## Simulation
https://wokwi.com/projects/484361013426749441
