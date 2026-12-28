# Components

## Drone

### Minimum

* **1 Microcontroller:** [STM32F411RET6](https://www.st.com/en/microcontrollers-microprocessors/stm32f411re.html) ([Datasheet](https://www.st.com/resource/en/datasheet/stm32f411ce.pdf))

* **1 Inertial measurement unit (IMU):** [LSM6DSO](https://www.st.com/en/mems-and-sensors/lsm6dso.html) ([Datasheet](https://www.st.com/resource/en/datasheet/lsm6dso.pdf))

* **1 Radio module:** nRF24L01+ module ([Nordic Semiconductor](https://www.nordicsemi.com/Products/nRF24-series))

* **1 Voltage regulator:** [NCP115ASN330T2G](https://www.mouser.fr/en/ProductDetail/onsemi/NCP115ASN330T2G?qs=byeeYqUIh0PuUump9WHLUw%3D%3D&srsltid=AY6E960n5_tm5kQyvR_oiMbkzLYSjpmQlI7W_ss5FnNkEKUQ8ph7A37g) ([Datasheet](https://www.onsemi.com/download/data-sheet/pdf/ncp115-d.pdf))

* **4 MOSFETs (motors):** [N-MOSFET SI2302](https://www.vishay.com/en/product/71831/) ([Datasheet](https://www.vishay.com/docs/71831/si2302ad.pdf))

* **4 flyback diodes (motors):** [B340A-13-F](https://eu.mouser.com/datasheet/3/175/1/ds30891.pdf)

* **4 10 kΩ SMD resistors (gate-source of the motor MOSFETs)**

* **4 (2 CW + 2 CCW) brushed motors:** 7x16 mm, 0.8 mm shaft, 19000 KV [BetaFPV](https://betafpv.com/products/7x16mm-19000kv-brushed-motors-2cw-2ccw)

* **4 LEDs:** 1 green, 1 red and 2 white

* **1 push button**

* **1 switch:** on/off

### Optional

* **3 proximity sensors:** [VL53L1X](https://www.st.com/en/imaging-and-photonics-solutions/vl53l1x) ([Datasheet](https://www.st.com/resource/en/datasheet/vl53l1x.pdf))

* **1 Buzzer**

## Radio controller

* **1 Microcontroller:** [STM32G031K8](https://www.st.com/en/microcontrollers-microprocessors/stm32g031k8.html) ([Datasheet](https://www.st.com/resource/en/datasheet/stm32g031k8.pdf))

* **1 Radio module:** nRF24L01+ module ([Nordic Semiconductor](https://www.nordicsemi.com/Products/nRF24-series))

* **2 joysticks:** KY-023 2-axis analog joystick module

* **6 push buttons**

* **2 LEDs:** 1 green and 1 red

* **1 Voltage regulator:**[NCP115ASN330T2G](https://www.mouser.fr/en/ProductDetail/onsemi/NCP115ASN330T2G?qs=byeeYqUIh0PuUump9WHLUw%3D%3D&srsltid=AY6E960n5_tm5kQyvR_oiMbkzLYSjpmQlI7W_ss5FnNkEKUQ8ph7A37g) ([Datasheet](https://www.onsemi.com/download/data-sheet/pdf/ncp115-d.pdf))

* **1 switch**

* **1 Buzzer**

## Miscellaneous

* **1 ST-LINK/V2:** for programming and debugging the STM32s via SWD
