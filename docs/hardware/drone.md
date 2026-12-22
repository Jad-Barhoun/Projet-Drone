# Drone

## Architecture

| Fonction | Composant |
|---|---|
| Microcontrôleur | STM32F411RET6, quartz 8 MHz |
| Centrale inertielle (IMU) | LSM6DSO16ISTR, I²C |
| Radio | Module nRF24L01+, SPI |
| Moteurs | 4 moteurs à balais commandés par des MOSFET canal N SI2302 (PWM) |
| Alimentation | Batterie 1 cellule (3,7 à 4,2 V), régulateur 3,3 V NCP115 |
| Programmation | SWD |

## Orientation des LED

| Couleur | Position |
|---|---|
| Rouge | Gauche |
| Verte | Droite |
| Blanche | Avant |
| Blanche | Arrière |

## Schéma électrique
(Je mets l'image du circuit après)
<!--
<figure class="course-figure">
    <a href="../../images/drone_schematic.png"><img src="../../images/drone_schematic.png" alt="Schéma électrique du drone"></a>
    <figcaption>Schéma du drone, brouillon v0.1.0 (daté du 30/09/2026)</figcaption>
</figure>

[Télécharger le PDF](https://github.com/Jad-Barhoun/Projet-Drone/blob/main/hardware/Drone_Electrical_Schematic_v0.1.0_Draft.pdf)
-->
## PCB de test

La version de test remplace les diodes de roue libre des moteurs par une résistance et une LED sur chaque sortie MOSFET, et ajoute des connecteurs pour mesurer les signaux.
(Je mets l'image du circuit après)

<!--
<figure class="course-figure">
    <a href="../../images/drone_test_schematic.png"><img src="../../images/drone_test_schematic.png" alt="Schéma du PCB de test du drone"></a>
    <figcaption>Schéma du PCB de test, brouillon v0.1.0 (daté du 31/10/2026)</figcaption>
</figure>

- [Schéma de test (PDF)](https://github.com/Jad-Barhoun/Projet-Drone/blob/main/hardware/Drone_Electrical_Schematic_test_v0.1.0_Draft.pdf)
- [Projet Altium](https://github.com/Jad-Barhoun/Projet-Drone/tree/main/hardware/PCB_Drone_Test)
-->