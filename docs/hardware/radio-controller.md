# Radio controller

## Architecture

| Function | Component |
|---|---|
| Microcontroller | STM32G031K8 |
| Radio | nRF24L01+ module, SPI |
| Inputs | 2 KY-023 joysticks, 6 push buttons |
| Outputs | Red and green LEDs, buzzer |
| Power supply | 1-cell battery (3.7 to 4.2 V), MCP1700 3.3 V regulator <p style="color: #FF0000;">(!!! Must be changed again to use the NCP115, like the drone's)</p>|
| Programming | SWD |

## Electrical schematic
(I will add the circuit image later)
<!--
<figure class="course-figure">
    <a href="../../images/rc_schematic.png"><img src="../../images/rc_schematic.png" alt="Radio controller electrical schematic"></a>
    <figcaption>Radio controller schematic, draft v0.1.0 (dated 01/10/2026)</figcaption>
</figure>

[Download the PDF](https://github.com/Jad-Barhoun/Projet-Drone/blob/main/hardware/RC__Electrical_Schematic_v0.1.0_Draft.pdf)
-->