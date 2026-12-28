# Drone

## Architecture

| Function | Component |
|---|---|
| Microcontroller | STM32F411RET6, 8 MHz crystal |
| Inertial measurement unit (IMU) | LSM6DSO16ISTR, I²C |
| Radio | nRF24L01+ module, SPI |
| Motors | 4 brushed motors driven by SI2302 N-channel MOSFETs (PWM) |
| Power supply | 1-cell battery (3.7 to 4.2 V), NCP115 3.3 V regulator |
| Programming | SWD |

## LED orientation

| Color | Position |
|---|---|
| Red | Left |
| Green | Right |
| White | Front |
| White | Back |

## Electrical schematic
(I will add the circuit image later)
<!--
<figure class="course-figure">
    <a href="../../images/drone_schematic.png"><img src="../../images/drone_schematic.png" alt="Drone electrical schematic"></a>
    <figcaption>Drone schematic, draft v0.1.0 (dated 30/09/2026)</figcaption>
</figure>

[Download the PDF](https://github.com/Jad-Barhoun/Projet-Drone/blob/main/hardware/Drone_Electrical_Schematic_v0.1.0_Draft.pdf)
-->
## Test PCB

The test version replaces the motor flyback diodes with a resistor and an LED on each MOSFET output, and adds connectors for measuring the signals.
(I will add the circuit image later)

<!--
<figure class="course-figure">
    <a href="../../images/drone_test_schematic.png"><img src="../../images/drone_test_schematic.png" alt="Drone test PCB schematic"></a>
    <figcaption>Test PCB schematic, draft v0.1.0 (dated 31/10/2026)</figcaption>
</figure>

- [Test schematic (PDF)](https://github.com/Jad-Barhoun/Projet-Drone/blob/main/hardware/Drone_Electrical_Schematic_test_v0.1.0_Draft.pdf)
- [Altium project](https://github.com/Jad-Barhoun/Projet-Drone/tree/main/hardware/PCB_Drone_Test)
-->