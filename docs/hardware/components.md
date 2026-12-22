# Composants

## Drone

### Minimum

* **1 Microcontrôleur :** [STM32F411RET6](https://www.st.com/en/microcontrollers-microprocessors/stm32f411re.html) ([Fiche technique](https://www.st.com/resource/en/datasheet/stm32f411ce.pdf))

* **1 Centrale inertielle (IMU) :** [LSM6DSO](https://www.st.com/en/mems-and-sensors/lsm6dso.html) ([Fiche technique](https://www.st.com/resource/en/datasheet/lsm6dso.pdf))

* **1 Module radio :** module nRF24L01+ ([Nordic Semiconductor](https://www.nordicsemi.com/Products/nRF24-series))

* **1 Régulateur de tension :** [NCP115ASN330T2G](https://www.mouser.fr/en/ProductDetail/onsemi/NCP115ASN330T2G?qs=byeeYqUIh0PuUump9WHLUw%3D%3D&srsltid=AY6E960n5_tm5kQyvR_oiMbkzLYSjpmQlI7W_ss5FnNkEKUQ8ph7A37g) ([Fiche technique](https://www.onsemi.com/download/data-sheet/pdf/ncp115-d.pdf))

* **4 MOSFET (moteurs) :** [MOSFET-N SI2302](https://www.vishay.com/en/product/71831/) ([Fiche technique](https://www.vishay.com/docs/71831/si2302ad.pdf))

* **4 diodes de roue libre (moteurs) :** [B340A-13-F](https://eu.mouser.com/datasheet/3/175/1/ds30891.pdf)

* **4 résistances CMS 10 kΩ (grille-source des MOSFET moteurs)**

* **4 (2 CW + 2 CCW) moteurs à balais :** 7x16 mm, axe 0,8 mm, 19000 KV [BetaFPV](https://betafpv.com/products/7x16mm-19000kv-brushed-motors-2cw-2ccw)

* **4 LED :** 1 verte, 1 rouge et 2 blanches

* **1 bouton-poussoir**

* **1 interrupteur :** marche/arrêt

### Optionnel

* **3 capteurs de proximité :** [VL53L1X](https://www.st.com/en/imaging-and-photonics-solutions/vl53l1x) ([Fiche technique](https://www.st.com/resource/en/datasheet/vl53l1x.pdf))

* **1 Buzzer**

## Télécommande

* **1 Microcontrôleur :** [STM32G031K8](https://www.st.com/en/microcontrollers-microprocessors/stm32g031k8.html) ([Fiche technique](https://www.st.com/resource/en/datasheet/stm32g031k8.pdf))

* **1 Module radio :** module nRF24L01+ ([Nordic Semiconductor](https://www.nordicsemi.com/Products/nRF24-series))

* **2 joysticks :** KY-023 module joystick analogique 2 axes

* **6 boutons-poussoirs**

* **2 LED :** 1 verte et 1 rouge

* **1 Régulateur de tension :**[NCP115ASN330T2G](https://www.mouser.fr/en/ProductDetail/onsemi/NCP115ASN330T2G?qs=byeeYqUIh0PuUump9WHLUw%3D%3D&srsltid=AY6E960n5_tm5kQyvR_oiMbkzLYSjpmQlI7W_ss5FnNkEKUQ8ph7A37g) ([Fiche technique](https://www.onsemi.com/download/data-sheet/pdf/ncp115-d.pdf))

* **1 interrupteur**

* **1 Buzzer**

## Divers

* **1 ST-LINK/V2:** pour programmer et déboguer les STM32 via SWD
