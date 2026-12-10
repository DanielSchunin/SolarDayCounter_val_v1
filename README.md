# SolarDayCounter_val_v1
SPV1050TTR based compact battery and power board for small, solar-energy-autonomous microcontroller focused applications with usb c charging. Now expanded with a esp32 for driving a epaper display.

![Board Image Front](<./SolarDayCounter.png>)

![Board Image Back](<./SolarDayCounter1.png>)

![Layout](<./Overview Routing.png>)

This compact 4 Layer board uses a SPV1050TTR to charge a LiFePO4 CR123A Battery over a small Solar panel or a USB-C Port. This is used to power a ESP-32-C2, which then powers a Epaper display connected over 6 Wire SPI. This is perfect to then periodically update this epaper display with information like a Countdown timer, without having connected to power all the time, the Solar panel is enough. This board features 4 Buttons to control the Microcontroller and Ports for Programming and JTAG Debugging (Buttons and JTAG are tied to the same pins, and cant be used at the same time).

This board is EMC-optimized and has static discharge Protections using TSV Diodes. There is a completely uninterrupted Groundplane and GND-Via Stitching around the Crystal. High Frequency signals like the Programming and SPI Lines are short and direct with no Vias.



## Manufacturing
Its a small and compact at only 54.4x18.9mm and for that reason mostly uses 0402 components wherever possible.
This board is optimized to be partially populated by JLCPCB and then finished by hand. Common resistors and capacitors can be populated cheaply, while non-standard values like the R1-R6 configuration have large footprints to be easily hand-soldered.
Ports, headers, R1-R6, and the inductor are meant to be hand-soldered, while it is recommended to pay the fee to let JLCPCB solder the main SPV1050TTR- and ESP-32 chip due to the small pad sizes.
This project is optimized for JLCPCB's base profile with no upcharge options. It is a 4 Layer board, with the buildup Signal-GND-3.3V-Signal. 

##Part Choices
The SPV1050TTR is able to collect energy even in the low milliwatts, which makes it ideal for a little Desktop Solarpanel, which will only get ambient light. It also has a battery management and Voltage regulator build in, which makes it a very useful small package. 

Ideally, the solar input diode would be replaced with an ideal diode, such as a MAX40200. However, the chosen solar panel reaches 6 V on a sunny day, which is over the V_(max) of 5.5 V of that particular chip.
An alternative with a higher voltage, such as the NSR0520V2, would be ideal. However, these are currently out of stock with long lead times. The PMEG2010BER,115 diode is inexpensive and has acceptable small losses.

The ESP-32-C2 was chosen due to its extreme power efficiency during deep-sleep, its Library support, low cost, and just enough pins to support all the features for this Project. The antenna is not used, as the SPV1050TTR can only supply 100mA through its regulator, with ESP-32s usually peaking at 500mA during signal use. Also it would require a companion app to keep the online functionality and firmware updated.

A LiFePO4 CR123A Battery was chosen as it has a Higher Recharge Cycle amount over standard Lipo Batteries and a Microcontroller friendly Output voltage, should you want to directly power something directly off the battery, as the internal Power regulator is limited to 100mA. However, due to its size and to prevent users from accidentally placing a lithium or even alkaline battery in the product, the CR123A battery holder  was chosen. This makes it more likely that users will specifically order the standardised but uncommon LiFePO4 CR123A battery as a replacement. In theory, as the LiFePO4 battery has a lower maximum voltage, the chip will never overcharge a classic Lipo type of battery. The higher voltage will not directly damage U1 , which is rated to 5.2 V; however, if a
revision connects elements directly to the battery, this could pose a risk.
Undervolting a LiPo to 2.5 V may damage the LiPo itself, although it is unlikely to cause a fire in the product. A large warning to use the correct battery is recommended in the
battery compartment.
As the battery energyflow is bidiractional a simple diode cannot be used for protection. The battery holder has physical protection built in to prevent mixed-up of polarity

The Resistors for the USB-C Port, that tell the upstream device to supply 5 Volts, are deliberately chosen as 0603 over 0402 to better resist static discharges. 

## Resistor Network Calculations

The SPV1050 relies on two highly specific resistor voltage dividers. Because this is an ultra-low power harvesting application, all resistor networks must have a total resistance in the megaohm ($M\Omega$) range to prevent parasitic battery drain. 1% tolerance resistors are highly recommended to ensure switching thresholds remain safe for both the LiFePO4 cell and the ESP32.

> **Battery Protection (UVP & EOC):** The internal pass transistor is controlled by a voltage divider (R4, R5, R6) to protect the LiFePO4 battery from deep discharge and the microcontroller from overvoltage. The total resistance must be between $10\ M\Omega$ and $20\ M\Omega$.
>
> To safely power the ESP32 (which has an absolute maximum rating of $3.6\ V$) while factoring in a $\pm 3\%$ worst-case tolerance stack, we target a nominal End-of-Charge ($V_{EOC}$) of $3.46\ V$ and an Undervoltage Protection ($V_{UVP}$) of $2.52\ V$.
>
> **R4:** $6.2\ M\Omega$ | **R5:** $1.6\ M\Omega$ | **R6:** $4.3\ M\Omega$ *(Total:* $12.1\ M\Omega$*)*
>
> $V_{EOC} = 1.23\ V \times (12.1\ M\Omega / 4.3\ M\Omega) = 3.46\ V$
>
> $V_{UVP} = 1.23\ V \times (12.1\ M\Omega / 5.9\ M\Omega) = 2.52\ V$

By targeting $3.46\ V$, even if all components drift to their maximum positive error limits, the peak voltage will safely cap at $\approx 3.56\ V$.

> **MPPT Configuration:** To extract maximum power from a $6.0\ V$ solar panel with a $75\%$ Maximum Power Point ratio, we use a second divider (R1, R2, R3). The target maximum MPP voltage ($V_{MPP(MAX)}$) must be configured to sit at least $100\ mV$ below the $V_{UVP}$ threshold, so we target $2.4\ V$.
>
> **R1:** $6.2\ M\Omega$ | **R2:** $1.0\ M\Omega$ | **R3:** $3.0\ M\Omega$ *(Total:* $10.2\ M\Omega$*)*
>
> $R1 = 10.2\ M\Omega \times [1 - (2.4\ V / 6.0\ V)] \approx 6.2\ M\Omega$
>
> $R2 = 10.2\ M\Omega \times (2.4\ V / 6.0\ V) \times (1 - 0.75) \approx 1.0\ M\Omega$
>
> $R3 = 10.2\ M\Omega \times (2.4\ V / 6.0\ V) \times 0.75 \approx 3.0\ M\Omega$

