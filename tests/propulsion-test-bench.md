# Propulsion test bench

**Status:** proposal, tests not started. Values marked **TBD** must be filled in by the team before testing.

## Objective

The bench measures one motor and propeller at a time, then the four motors together. It must answer these questions:

1. How much thrust does each motor produce for a given PWM duty cycle and supply voltage?
2. How much current does it draw, and can the MOSFET and the battery supply it safely?
3. Is there enough thrust to lift the drone and control it?
4. Are the four motors similar enough, or does the firmware need a correction for each motor?

## Components under test

See the full [component list](../docs/hardware/components.md).

| Component | Known data | To be defined |
|---|---|---|
| 4 motors (2 CW + 2 CCW) | [BetaFPV](https://betafpv.com/products/7x16mm-19000kv-brushed-motors-2cw-2ccw), brushed, 7x16 mm, 0.8 mm shaft, 19000 KV, 3.7 V | Current and thrust |
| 4 MOSFETs | [N-MOSFET SI2302](https://www.vishay.com/docs/71831/si2302ad.pdf), 2.1 A continuous at 25 °C | Temperature at full load |
| 4 flyback diodes | [B340A-13-F](https://eu.mouser.com/datasheet/3/175/1/ds30891.pdf) | |
| 4 propellers (2 CW + 2 CCW) | Must fit the 0.8 mm motor shaft | Model and diameter: **TBD** |
| Battery | 1 cell, 3.7 to 4.2 V | Capacity and discharge rating: **TBD** |
| Complete drone | | Mass `m`: **TBD** |

## Bench design

### Possible idea: mechanical setup

This setup can be used if the equipment is available.

![Possible mechanical setup of the propulsion test bench](../images/propulsion_test_bench.png)

The motor is mounted **upside down** on a rigid stand placed on a precision scale. The propeller then blows air upwards, away from the scale, and its thrust pushes the stand down. After taring, the scale directly displays the thrust in grams.

- Keep walls, hands and objects away from the propeller, above and below it.
- Use thin, flexible motor wires and fix them so that they do not pull on the stand.
- Use the same propeller and rotation direction as on the drone. A reversed motor or a wrong propeller gives a false result.

### Electrical setup

![Wiring of one motor on the test bench](../images/propulsion_wiring.png)

- The bench uses the same power stage as the [drone](../docs/hardware/drone.md): SI2302 MOSFET, B340A diode and a 10 kΩ gate-source resistor.
- Place the two capacitors close to the MOSFET and the motor.
- Connect the grounds of the supply, the power stage and the PWM source together.
- Measure the voltage at the power stage, not at the power supply, to exclude the voltage drop in the wires.

**Do not connect the motors to the outputs of the drone test PCB.** Its outputs have a resistor and an LED instead of the flyback diodes, so the motors cannot run from it. It can only be used as a PWM source.

### Equipment

| Equipment | Use | Minimum requirement | Available? |
|---|---|---|---|
| Precision scale | Thrust | 0.1 g resolution (0.01 g preferred) | **TBD** |
| Lab power supply | Constant voltage, current limit | 3 to 4.5 V, 3 A | **TBD** |
| Multimeter | Voltage at the power stage | 0.01 V resolution | **TBD** |
| Arduino Uno or drone test PCB | PWM generation | 1 PWM output | **TBD** |
| Oscilloscope | Check of the PWM signal | | **TBD** |
| Thermometer or thermal camera | Motor and MOSFET temperature | | **TBD** |

**Optional improvement:** the scale can be replaced by a load cell (a force sensor) connected to an Arduino through an HX711 amplifier module. The Arduino then records the thrust automatically, instead of someone reading the scale and writing down each value.

### Test firmware

The PWM signal can come from either of these sources:

- **Arduino Uno:** the simplest solution, with the short program below. Connect pin 9 to the MOSFET gate and the Arduino GND to the common ground.
- **Drone test PCB:** the PWM signals of the four motors and GND are available on connector J9. This is closer to the real drone, but the STM32 firmware must be written first.

Use a PWM frequency of 20 kHz, which is above the audible range, and keep the same frequency on the drone. The Arduino drives the MOSFET with 5 V instead of 3.3 V, so the thrust can be slightly different on the drone. Check a few points again with the STM32.

Arduino Uno program: type a duty cycle from 0 to 100 in the Serial Monitor (9600 baud, with "Newline" selected). Sending 0 or an empty line stops the motor.

```cpp
// 20 kHz PWM on pin 9 (Arduino Uno, Timer 1)
const int MOTOR_PIN = 9;

void setDuty(int percent) {
  percent = constrain(percent, 0, 100);
  if (percent == 0) {
    TCCR1A &= ~_BV(COM1A1);        // disconnect the PWM: output stays at 0 V
  } else {
    OCR1A = percent * 8 - 1;       // 800 timer steps = 100 %
    TCCR1A |= _BV(COM1A1);
  }
  Serial.print("Duty cycle (%): ");
  Serial.println(percent);
}

void setup() {
  digitalWrite(MOTOR_PIN, LOW);
  pinMode(MOTOR_PIN, OUTPUT);
  TCCR1A = _BV(WGM11);                          // fast PWM, no output yet
  TCCR1B = _BV(WGM13) | _BV(WGM12) | _BV(CS10); // no prescaler
  ICR1 = 799;                                   // 16 MHz / 800 = 20 kHz
  Serial.begin(9600);
  setDuty(0);
}

void loop() {
  if (Serial.available()) {
    setDuty(Serial.readStringUntil('\n').toInt());
  }
}
```

To understand the timer settings (`TCCR1A`, `TCCR1B`, `ICR1` and `OCR1A`), see the chapter "16-bit Timer/Counter1 with PWM" in the [ATmega328P datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-7810-Automotive-Microcontrollers-ATmega328P_Datasheet.pdf) (the microcontroller of the Arduino Uno).

## Safety

- Wear safety glasses. Keep fingers, hair and cables away from the propellers.
- Remove the propeller for every test that does not need it.
- Check that the motor, propeller and stand are firmly fixed before each run.
- **Use a safety net when testing the four propellers together (as a drone).**
- Limit the power supply current to 2 A when testing one motor.
- Never block a running motor.
- Stop immediately if there is smoke, a smell, strong vibration or abnormal heating.
- Never use a swollen or damaged battery, and never leave a LiPo battery unattended.

## Test plan

Do the tests in this order. Each one must pass before the next one starts.

| No. | Test | Propeller | Supply | Purpose |
|---|---|---|---|---|
| 1 | Power stage without motor | No | 3.7 V | Check the PWM signal, wiring and gate voltage |
| 2 | Motor without load | No | 3.7 V | Check rotation direction, starting duty cycle and no-load current |
| 3 | Thrust against PWM | Yes | 3.7 V | Obtain the main thrust and current curves |
| 4 | Effect of voltage | Yes | 4.2 V | Compare a full battery with test 3 |
| 5 | Motor comparison | Yes | 3.7 V | Repeat test 3 on all four motors |
| 6 | Endurance | Yes | 3.7 V | Check temperatures at the hover duty cycle |
| 7 | Four motors on battery, with the safety net | Yes | Battery | Measure the battery voltage drop and total current |

### Procedure for tests 3, 4 and 5

1. Note the motor number, propeller, supply voltage, PWM frequency and room temperature.
2. Check the scale with a known mass, then place the bench on it.
3. Tare the scale with the motor stopped. Taring means pressing the "Tare" (or "Zero") button, so that the scale displays 0 g with the bench on it. It then shows only the thrust, not the weight of the bench.
4. Set the duty cycle and wait 3 to 5 seconds for the reading to stabilize.
5. Record the thrust, voltage at the power stage, and average current.
6. Return to 0 % and check that the scale goes back to zero. If it does not, tare it and repeat the point.
7. Let the motor cool for about 30 seconds, then move to the next duty cycle.
8. Repeat the full series three times (runs 1, 2 and 3) and calculate the average.

If the power supply reaches its current limit, stop the series and note the duty cycle. The points above it are not valid, and the choice of MOSFET must be reviewed.

### Procedure for test 7

1. Fix the drone or the four-motor frame firmly to a heavy support and install the safety net around it. This test measures the battery, not the thrust.
2. Start with a fully charged battery and note its voltage.
3. Increase the four duty cycles together, in steps of 10 %.
4. Record the battery voltage and the total current at each step.
5. Stop if the battery voltage drops below 3.3 V, or if the current exceeds the maximum battery current.

## Calculations

| Quantity | Formula |
|---|---|
| Electrical power (W) | voltage x current |
| Efficiency (g/W) | thrust / electrical power |
| Hover thrust per motor (g) | `m` / 4 |
| Thrust-to-weight ratio | (4 x maximum thrust per motor) / `m` |
| Maximum battery current (A) | capacity (Ah) x discharge rating (C) |

**Thrust example**, with an assumed drone mass of 40 g: each motor must produce 10 g to hover, and at least 20 g at full power for a thrust-to-weight ratio of 2.

**Battery example**, with an assumed battery marked "300 mAh, 25C": the maximum current is 0.3 Ah x 25 = 7.5 A. The four motors together must draw less than this, so less than about 1.9 A each.

## Acceptance criteria

These limits are proposals, to be confirmed with the supervisor.

| Criterion | Proposed limit |
|---|---|
| Thrust-to-weight ratio | At least 2 |
| Hover duty cycle | At most 60 %, to keep a margin for control |
| Average current per motor | Below 2.1 A (MOSFET continuous rating) |
| Total current of the four motors | Below the maximum battery current |
| Thrust difference between motors at the same duty cycle | At most 10 %, otherwise correct it in the firmware |
| Difference between runs 1, 2 and 3 | At most 5 % |
| Motor and MOSFET surface temperature after 3 minutes at hover | Below 60 °C |
| Battery voltage at maximum total current | Above 3.3 V |

## Results

### Thrust measurements

Use one table for each motor and voltage. Each point is measured three times (runs 1, 2 and 3) to check that the result is repeatable. Write the average voltage and current of the three runs.

Motor: **TBD**, propeller: **TBD**, supply: **TBD**, PWM frequency: **TBD**, date: **TBD**

| Duty cycle (%) | Voltage (V) | Current (A) | Thrust, run 1 (g) | Thrust, run 2 (g) | Thrust, run 3 (g) | Average thrust (g) | Power (W) | Efficiency (g/W) |
|---|---|---|---|---|---|---|---|---|
| 0 | | | | | | | | |
| 10 | | | | | | | | |
| 20 | | | | | | | | |
| 30 | | | | | | | | |
| 40 | | | | | | | | |
| 50 | | | | | | | | |
| 60 | | | | | | | | |
| 70 | | | | | | | | |
| 80 | | | | | | | | |
| 90 | | | | | | | | |
| 100 | | | | | | | | |

### Expected outputs

- Curves of thrust, current and efficiency against duty cycle.
- The hover duty cycle and the thrust-to-weight ratio.
- A thrust-to-PWM relation for each motor, for the flight control firmware.
- A decision on the motor, propeller, MOSFET and battery: keep or replace.

Store the raw measurements as CSV files in `tests/propulsion/`, and update the [test summary](../docs/tests.md) with the results.

## Work steps

| Step | Deliverable | Responsible | Status |
|---|---|---|---|
| Choose the propeller and battery, estimate the drone mass | Updated [component list](../docs/hardware/components.md) | **TBD** | To do |
| Check the available equipment | Completed equipment table | **TBD** | To do |
| Build the stand and the power stage | Photos and wiring check | **TBD** | To do |
| Prepare the PWM source (Arduino or test PCB) | Code in the repository | **TBD** | To do |
| Run tests 1 to 7 | CSV files and result tables | **TBD** | To do |
| Analyze the results | Curves and component decision | **TBD** | To do |
