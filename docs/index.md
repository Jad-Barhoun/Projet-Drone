# Projet-Drone

A mini FPV drone and its radio controller, designed as part of an ET5 project at Polytech Paris-Saclay.

## Overview

| Subsystem | Microcontroller | Main components |
|---|---|---|
| [Drone](hardware/drone.md) | STM32F411RET6 | LSM6DSO16ISTR IMU, nRF24L01+ radio, 4 brushed motors |
| [Radio controller](hardware/radio-controller.md) | STM32G031K8 | nRF24L01+ radio, 2 joysticks, 6 buttons |

## Project status

| Item | Status |
|---|---|
| Drone electrical schematic | Draft v0.1.0 |
| Radio controller electrical schematic | Draft v0.1.0 |
| Test PCB (Altium project) | Present in the repository |
| Microcontroller and radio module tests | To do |
| IMU, motor and lift tests | To do |
| Final PCB routing | To do |

## Repository layout

    docs/        # This documentation
    hardware/    # Schematics, test PCB, component list
    mkdocs.yml   # Site configuration

## Team

- Jad BARHOUN
- Abdallah EL-CHEIKH
- Nour-El-Dine MAKHLOUF

**Supervisor:** Charly PECQUEUX-GUÉZÉNEC
