# Automated Conveyor Sorting System

A UVic MECH 458 team project that used an ATmega2560 to sort aluminum, steel, white plastic, and black plastic into four bins on an existing lab conveyor. I designed the control sequence, wrote and programmed the embedded C firmware in Microchip Studio (Atmel Studio), and drew the system schematic in KiCad.

**[Watch the conveyor demo on YouTube](https://www.youtube.com/watch?v=seTcwsVcCvs)**

## How it works

1. **Classify and queue.** As each part passed the optical sensor, the firmware sampled its reflectivity through the ADC. It used the lowest reading and calibrated thresholds to classify the part, then stored the result in a linked-list queue so multiple parts could be in transit.
2. **Position the bin.** A Hall-effect sensor established the carousel's home position. When an exit sensor triggered an interrupt, the firmware stopped the DC belt motor and used a lookup table to select the direction and number of steps for the carousel. A ramped stepping profile helped limit missed steps.
3. **Release and repeat.** Once the bin was aligned, the firmware restarted the PWM-driven belt, removed the sorted part from the queue, and updated the LCD counters. Pause and ramp-down controls let the operator pause the belt or finish sorting queued parts before stopping.

**Demonstration result:** All 48 parts (12 per category) were sorted correctly in each of three trials. Each run took approximately 38 seconds.

## KiCad schematic

[ATmega2560 pin mapping and indicators](docs/schematic-mcu.png) · [Sensors, motor drivers, switches, and LCD](docs/schematic-peripherals.png)

![KiCad schematic showing the conveyor interface, DC and stepper motor drivers, push buttons, and LCD](docs/schematic-peripherals.png)
