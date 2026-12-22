# Télécommande

## Architecture

| Fonction | Composant |
|---|---|
| Microcontrôleur | STM32G031K8 |
| Radio | Module nRF24L01+, SPI |
| Entrées | 2 joysticks KY-023, 6 boutons-poussoirs |
| Sorties | LED rouge et verte, buzzer |
| Alimentation | Batterie 1 cellule (3,7 à 4,2 V), régulateur 3,3 V MCP1700 <p style="color: #FF0000;">(!!! Il faut rechanger et utiliser NCP115 comme celui du drone)</p>|
| Programmation | SWD |

## Schéma électrique
(Je mets l'image du circuit après)
<!--
<figure class="course-figure">
    <a href="../../images/rc_schematic.png"><img src="../../images/rc_schematic.png" alt="Schéma électrique de la télécommande"></a>
    <figcaption>Schéma de la télécommande, brouillon v0.1.0 (daté du 01/10/2026)</figcaption>
</figure>

[Télécharger le PDF](https://github.com/Jad-Barhoun/Projet-Drone/blob/main/hardware/RC__Electrical_Schematic_v0.1.0_Draft.pdf)
-->