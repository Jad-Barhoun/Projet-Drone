# Projet-Drone

Un mini drone FPV et sa télécommande, conçus dans le cadre d'un projet ET5 à Polytech Paris-Saclay.

## Vue d'ensemble

| Sous-système | Microcontrôleur | Composants principaux |
|---|---|---|
| [Drone](hardware/drone.md) | STM32F411RET6 | Centrale inertielle LSM6DSO16ISTR, radio nRF24L01+, 4 moteurs à balais |
| [Télécommande](hardware/radio-controller.md) | STM32G031K8 | Radio nRF24L01+, 2 joysticks, 6 boutons |

## État du projet

| Élément | État |
|---|---|
| Schéma électrique du drone | Brouillon v0.1.0 |
| Schéma électrique de la télécommande | Brouillon v0.1.0 |
| PCB de test (projet Altium) | Présent dans le dépôt |
| Tests des microcontrôleurs et des modules radio | À faire |
| Tests de la centrale inertielle, des moteurs et de la portance | À faire |
| Routage du PCB final | À faire |

## Organisation du dépôt

    docs/        # Cette documentation
    hardware/    # Schémas, PCB de test, liste des composants
    mkdocs.yml   # Configuration du site

## Équipe

- Jad BARHOUN
- Abdallah EL-CHEIKH
- Nour-El-Dine MAKHLOUF

**Encadrant :** Charly PECQUEUX-GUÉZÉNEC
