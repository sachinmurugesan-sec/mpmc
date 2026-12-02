# Automatic Street Light Control System Using STM32


An ambient-light-responsive street light controller built on the **STM32F103C8T6 ("Blue Pill")**. A Light Dependent Resistor (LDR) in a voltage divider is read by the on-chip 12-bit ADC; when it gets dark, the firmware drives an LED (the "street light") on automatically, and switches it off again in daylight.

The firmware is **bare-metal**: it configures the RCC, GPIOA and ADC1 peripherals by writing directly to memory-mapped registers, with no HAL or other libraries.

> MPMC (Microprocessors & Microcontrollers) mini project.

---


## Why this project

Conventional street lighting often relies on manual switching or fixed-schedule timers. That wastes electrical energy during daylight and turns lights on late when the sky is overcast. Measuring the actual ambient light and switching automatically fixes both problems, with no human involved.

## Features

- Continuous ambient-light measurement with an LDR and the STM32's 12-bit ADC
- Automatic switching: LED **on** in darkness, **off** in light
- Bare-metal register-level C with deterministic behavior and a tiny memory footprint
- Adjustable darkness threshold (one constant in the code)
- Programmed over SWD with an ST-Link V2; runs standalone from USB power afterwards
- Complete design maths included, so every component value is justified

## How it works

```mermaid
flowchart LR
    A[Initialize clocks, GPIO, ADC] --> B[Read ADC on PA0<br/>0 to 4095]
    B --> C{ADC < 1500?}
    C -- Yes: dark --> D[PA1 HIGH<br/>LED ON]
    C -- No: light --> E[PA1 LOW<br/>LED OFF]
    D --> F[Wait about 100 ms]
    E --> F
    F --> B
```

1. The **LDR** and a **10 kΩ resistor** form a voltage divider between 3.3 V and ground. The midpoint goes to **PA0** (ADC1 channel 0).
2. In bright light the LDR resistance is low, so PA0 sits near 3.3 V (high ADC count). In darkness the LDR resistance rises into the megaohm range, so the 10 kΩ resistor pulls PA0 toward 0 V (low ADC count).
3. About every 100 ms the firmware starts a conversion, waits for the end-of-conversion flag, and reads the 12-bit result.
4. If the result is below the threshold (`dark_threshold = 1500`), PA1 is set high and the LED turns on. Otherwise PA1 is cleared and the LED turns off.

## Hardware

| Component | Specification | Role |
|---|---|---|
| Microcontroller board | STM32F103C8T6 "Blue Pill" (ARM Cortex-M3, 3.3 V logic) | Reads the LDR voltage (PA0) and drives the LED (PA1) |
| Programmer / debugger | ST-Link V2 USB dongle (SWD) | Flashes the firmware via SWCLK/SWDIO and supplies 3.3 V on the bench |
| Light sensor | 5 mm LDR (photoresistor) | Resistance falls as light increases |
| Divider resistor R1 | 10 kΩ carbon film | Pull-down forming the divider with the LDR |
| Street light load | 5 mm green LED | Simulates the street light fixture |
| LED resistor R2 | 220 Ω to 330 Ω | Limits LED current to protect PA1 |
| Prototyping | Breadboard and Dupont jumper wires | Solderless connections |

## Circuit



### Pin mapping

| STM32 pin | Function | Connection | Signal |
|---|---|---|---|
| PA0 | ADC1_IN0 (analog input) | Junction of LDR (to 3.3 V) and 10 kΩ resistor (to GND) | Analog, 0 to 3.3 V |
| PA1 | GPIO output, push-pull | LED anode via 220 Ω to 330 Ω resistor; LED cathode to GND | Digital, 0 or 3.3 V |
| SWCLK / SWDIO | Serial Wire Debug | ST-Link V2 SWCLK and SWDIO | Debug and programming |
| 3.3V / GND | Power | ST-Link V2 3.3 V and GND (or the Blue Pill's USB regulator) | DC, 3.3 V |

### Wiring checklist

1. LDR: one leg to **3.3 V**, the other leg to **PA0**.
2. 10 kΩ resistor: one end to **PA0** (same row as the LDR leg), the other end to **GND**.
3. **PA1** to one end of the 220 Ω resistor; the other end to the LED **anode** (longer leg).
4. LED **cathode** (shorter leg) to **GND**.
5. ST-Link V2: connect **SWCLK**, **SWDIO**, **GND** and **3.3 V** to the matching signals on the Blue Pill's SWD header.

> **Power safety:** during programming and bench testing the ST-Link supplies 3.3 V to the board. Before powering the Blue Pill from Micro-USB, **disconnect the ST-Link 3.3 V jumper wire** so you do not back-feed current into the host USB port.

### Real-life setup

<img width="960" height="1200" alt="ex 10" src="https://github.com/user-attachments/assets/4cc1484b-ec20-4d7c-a75f-2e94cba6b357" />



## Design calculations

All values below use $V_{CC} = V_{ref} = 3.3\ \text{V}$ and $R_1 = 10\ \text{k}\Omega$.

### 1. Voltage divider

The voltage at PA0 is the share of the supply dropped across $R_1$:

$$V_{PA0} = V_{CC} \cdot \frac{R_1}{R_1 + R_{LDR}}$$

A small $R_{LDR}$ (bright) gives $V_{PA0} \approx V_{CC}$. A large $R_{LDR}$ (dark) gives $V_{PA0} \approx 0$.

### 2. ADC conversion

A 12-bit ADC has $2^{12} = 4096$ levels, so the largest count is 4095. One step is:

$$V_{LSB} = \frac{V_{ref}}{2^{12}} = \frac{3.3}{4096} \approx 0.806\ \text{mV}$$

A voltage converts to a count as:

$$\text{ADC} \approx \frac{V_{PA0}}{V_{ref}} \times 4095$$

### 3. Darkness threshold

The firmware uses 1500 counts. In volts:

$$V_{th} = \frac{1500}{4095} \times 3.3 \approx 1.21\ \text{V}$$

Rearranging the divider equation, $R_1 + R_{LDR} = V_{CC} R_1 / V_{th}$, gives the LDR resistance at the threshold:

$$R_{LDR} = R_1\left(\frac{V_{CC}}{V_{th}} - 1\right) = 10\ \text{k}\Omega \times \left(\frac{3.3}{1.21} - 1\right) \approx 17.3\ \text{k}\Omega$$

**The LED turns on when the LDR resistance rises above about 17.3 kΩ (ADC count below 1500).**

### 4. Check against the test conditions

| Condition | $R_{LDR}$ | $V_{PA0}$ | ADC count | LED |
|---|---|---|---|---|
| Direct flashlight | 1 to 3 kΩ | 3.00 to 2.54 V | 3723 to 3150 | Off |
| Normal room light | 5 to 10 kΩ | 2.20 to 1.65 V | 2730 to 2048 | Off |
| LDR covered (night) | > 100 kΩ | < 0.30 V | < 372 | On |

### 5. LED current-limiting resistor

Assuming a typical green LED forward voltage $V_F \approx 2.0\ \text{V}$ (check your LED's datasheet), a PA1 high level of 3.3 V and a target current $I_F \approx 5\ \text{mA}$:

$$R_2 = \frac{V_{OH} - V_F}{I_F} = \frac{3.3 - 2.0}{0.005} = 260\ \Omega$$

The nearest standard values give:

$$I_{220} = \frac{1.3}{220} \approx 5.9\ \text{mA}, \qquad I_{330} = \frac{1.3}{330} \approx 3.9\ \text{mA}$$

Both are bright enough and low enough for the GPIO pin to drive safely.

## Firmware

The complete source is in [`src/main.c`](src/main.c).

### Register configuration

| Step | Register (address) | What is set |
|---|---|---|
| 1. Clock gating | `RCC_APB2ENR` (`0x40021018`) | Bit 2 enables GPIOA, bit 9 enables ADC1 |
| 2. GPIO modes | `GPIOA_CRL` (`0x40010800`) | PA0 bits [3:0] = `0000` (analog input); PA1 bits [7:4] = `0010` (push-pull output, 2 MHz) |
| 3. ADC sampling | `ADC1_SMPR2` (`0x40012410`) | Channel 0 sample time = 239.5 cycles for a stable reading |
| 4. ADC sequence | `ADC1_SQR3` (`0x40012434`) | Channel 0 is the first conversion |
| 5. ADC power and calibration | `ADC1_CR2` (`0x40012408`) | `ADON` powers the ADC; `CAL` self-calibrates it |
| 6. Conversion loop | `ADC1_SR` (`0x40012400`), `ADC1_DR` (`0x4001244C`) | Poll `EOC`, read the 12-bit result |
| 7. LED output | `GPIOA_ODR` (`0x4001080C`) | Bit 1 sets or clears PA1 |

### Core decision loop

```c
uint32_t dark_threshold = 1500;

while (1)
{
    ADC1_CR2 |= (1 << 0);                 // start conversion
    while (!(ADC1_SR & (1 << 1)));        // wait for EOC
    uint32_t ldr_value = ADC1_DR & 0x0FFF;

    if (ldr_value < dark_threshold)
        GPIOA_ODR |= (1 << 1);            // dark  -> LED ON
    else
        GPIOA_ODR &= ~(1 << 1);           // light -> LED OFF

    delay_ms(100);
}
```

`delay_ms()` is a simple busy-wait loop, so the 100 ms period is approximate. For precise timing, use the SysTick timer.

## Build and flash

**Requirements:** STM32CubeIDE, an ST-Link V2 (with its USB driver), and the circuit wired as above.

1. In STM32CubeIDE, create a new project for the **STM32F103C8T6** (File > New > STM32 Project).
2. Replace the contents of `Core/Src/main.c` (or the generated `Src/main.c`) with [`src/main.c`](src/main.c).
3. Build the project (hammer icon). It should compile with zero errors and zero warnings.
4. Connect the ST-Link V2 to the Blue Pill's SWD header (SWCLK, SWDIO, GND, 3.3 V) and plug it into USB.
5. Run or debug the project (play icon or bug icon) to flash the board over SWD.
6. Once flashed, the program is stored in non-volatile Flash and keeps running without the IDE.

**Running standalone:** unplug the ST-Link's 3.3 V wire first, then power the Blue Pill from Micro-USB (see the power safety note above).

## Testing and results

The project compiled with zero errors and zero warnings and was flashed via the ST-Link V2 GDB server. It was tested under three lighting conditions:

| Test condition | LDR resistance | PA0 voltage / ADC reading | PA1 output and LED |
|---|---|---|---|
| Direct flashlight | about 1 to 3 kΩ | above 2.5 V / above 3100 counts | LOW (0 V), LED **off** |
| Normal room light | about 5 to 10 kΩ | above 1.2 V / above 1500 counts | LOW (0 V), LED **off** |
| LDR covered (simulated night) | above 100 kΩ | below 0.5 V / below 600 counts | HIGH (3.3 V), LED **on** |

After closing STM32CubeIDE, the board kept the firmware in Flash and operated autonomously on independent power.

## Tuning the threshold

Change `dark_threshold` in `main.c` to make the light switch on earlier (brighter) or later (darker). Using $R_{LDR} = R_1\,(4095/T - 1)$ with $R_1 = 10\ \text{k}\Omega$:

| `dark_threshold` | PA0 voltage | LED turns on when LDR is above |
|---|---|---|
| 1000 | 0.81 V | about 31.0 kΩ (darker) |
| 1500 (default) | 1.21 V | about 17.3 kΩ |
| 2000 | 1.61 V | about 10.5 kΩ |
| 2500 | 2.01 V | about 6.4 kΩ (turns on earlier) |

LDRs vary a lot between parts, so measure your own LDR's resistance in the lighting you care about and pick the threshold from the table.

## Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| LED never turns on | Check LED polarity (long leg to the resistor), and confirm PA1 is wired to R2. Try raising `dark_threshold`. |
| LED always on | PA0 may be floating or shorted to GND. Re-check the LDR and 10 kΩ junction. Try lowering `dark_threshold`. |
| LED behaves backwards | The LDR and 10 kΩ resistor are swapped. The LDR must go to 3.3 V and the resistor to GND. |
| Erratic switching at twilight | Expected near the threshold; add hysteresis (see below). |
| ST-Link cannot connect | Re-check SWCLK/SWDIO/GND/3.3 V wiring, try a different USB port, and make sure the ST-Link driver is installed. |
| USB port or PC glitches when powering standalone | The ST-Link 3.3 V wire is still connected. Remove it before using Micro-USB power. |

## Future improvements

- **Relay driver for real lamps:** drive PA1 into an optocoupler-isolated relay module to switch high-voltage AC street lamps safely.
- **Software hysteresis:** use two thresholds so the light does not flicker at twilight, for example:

  ```c
  #define DARK_ON    1500   // turn ON below this
  #define LIGHT_OFF  1800   // turn OFF above this
  if (ldr_value < DARK_ON)        GPIOA_ODR |= (1 << 1);
  else if (ldr_value > LIGHT_OFF) GPIOA_ODR &= ~(1 << 1);
  ```
- **PWM dimming:** use a timer PWM output to run the LED at half brightness during late-night, low-traffic hours to save more energy.
- **Averaging:** average several ADC samples to reject noise.
- **Accurate timing:** replace the busy-wait delay with the SysTick timer.


