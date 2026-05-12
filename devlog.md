# Overview
## Goal
A lightweight, portable, long-life device to track data about hiking or other outdoor activities. Project should be open-source, using resources such as STM32CubeIDE for firmware development, KiCAD for hardware development, and Python for software development. The project should be available on GitHub after completion.

## Key features
* Minimum stats: timestamp, latitude, longitude, altitude, ambient temperature
* Water-resistant (as much as reasonably possible)
* Sufficient temperature tolerance for year-round use (-20~120°F or -30~50°C)
* LEDs and/or small display (e-ink, LCD, etc.) for visual feedback and quick stats
* One or more buttons for user interface (stat selection, settings, etc.)
* Data stored to MicroSD card for later analysis/plotting

## Optional features ("stretch goals")
* Extra stats: barometric pressure, velocity/acceleration (via IMU), compass heading
* White and/or red flashlights for emergency use (will quickly drain battery)
* Beeper, also for emergency use
* "Break mode" to suspend data collection (and save power) when not moving
* Built-in battery charger and replaceable (at end-of-life) battery
* Permanent storage or passthrough access to store (for data transfer without opening the device)

# Due diligence
## Block diagram
<img src="./Images/better_block_diagram.png" alt="System block diagram." width=600>

Notes:
* DC/DC converter is buck-boost with 0.5A max output, which should be more than enough for the selected parts
* Beeper and LEDs will likely be driven via NMOS to reduce current draw on the MCU pins
* BMIC and compass can each have their own I2C buses, since the MCU has four available
* Display also requires some GPIO which is not shown
* Still missing:
    * Power-on circuit (combo of button and MCU pin to ensure clean shutdown and prevent data corruption)
    * Battery holder (need something to mount the 18650 into, preferably keyed in some way so it can't be inserted in reverse)
    * Reverse polarity protection (simple PMOS as semi-ideal diode should work fine, since we don't care about backfeed protection)
* Outdated as of 23 April 2026:
    * GPS >> MAX-M10M + external passive antenna (for better signal integrity and no min GND plane size)
    * MCU >> STM32U545 (to match dev board)

## Comparison of display technologies
There are three major display technologies to consider for this project. These are LCD (**L**iquid **C**rystal **D**isplay), OLED (**O**rganic **L**ight-**E**mitting **D**iode), and E-ink. Each has its own benefits and drawbacks for this application, and these are summarized in the table below.
|          | LCD                                          | OLED                                       | E-ink                                                       |
|----------|----------------------------------------------|--------------------------------------------|-------------------------------------------------------------|
| **Pros** | Cheap<br>Simple interface (SPI)<br>Low power | Extreme temp range<br> More intense colors | Exceptionally low power<br>Easy to read<br>Relatively cheap |
| **Cons** | Limited color options                        | Very power hungry<br>Expensive             | Slow update rate<br>not tolerant of low temps               |

Based on this information, and the availability of parts utilizing each technology, LCD was selected for this project.

## Preliminary parts selection
* Battery: [Panasonic NCR18650GA](https://www.18650batterystore.com/collections/18650-batteries/products/panasonic-ncr18650ga-ga6)
    * Single 18650 cell is all we need
    * Shoot for 3Ah or more for good battery life
* Display: [CrystalFontz CFAG12864T3-NFH](https://www.crystalfontz.com/product/cfag12864t3nfh-sunlight-readable-low-power-lcd)
    * Good price, simple interface, low power consumption, and small size for a more portable end product
* BMIC: [Analog Devices MAX17303G](https://www.digikey.com/en/products/detail/analog-devices-inc-maxim-integrated/MAX17303G/17885206)
    * System-side fuel gauge with internal self-discharge detection
    * I2C communication with MCU
* GPS: [u-blox MAX-M10M-20B](https://www.digikey.com/en/products/detail/u-blox/max-m10m-20b/28314774)
    * Relatively low current (<30mA) GPS/GNSS with external antenna
    * UART communication with MCU
* GPS antenna: [The Antenna Company AC31001-100UF](https://www.digikey.com/en/products/detail/the-antenna-company/AC31001-100UF/28312643)
    * Passive antenna for Beidou, GNSS, and GPS (and others we don't care about)
    * Adhesive mounted with 100mm cable and U.FL connector
* Buttons: [C&K PTS526SK15SMTR2-LFS](https://www.digikey.com/en/products/detail/c-k/PTS526SK15SMTR2-LFS/10056626)
    * Thinking three of these… left, right, and select
    * Left and right scroll through the displayed settings (temperature, overall average speed, windowed average speed, elevation, etc.) and select is used in settings
    * Press and hold select to enter settings, then scroll through the menu to select the setting you want
    * For example, set the width of the averaging window for speed, e.g., 1min, 5min, 15min, 30min, 60min
* MCU: [STMicroelectronics STM32U545CET6Q](https://www.digikey.com/en/products/detail/stmicroelectronics/STM32U545CET6Q/20412791)
    * Low power (<17uA/MHz at max speed), 160MHz clock, 512 kB flash, 256 kB RAM, RTC, dual watchdog, 4x I2C, 5x USART/UART/LPUART, 1x SDMMC, 1.71~3.6V supply, -40~85°C
    * Probably not a bad idea to break out an extra UART with a USB-UART converter to allow serial communication and debugging
    * Programming will most likely be done via SWD for simplicity
* Temperature: [Eaton NRCE104K4050B1KS](https://www.digikey.com/en/products/detail/eaton-electronics-division/NRCE104K4050B1KS/16909244)
    * This should cover the temperature range we care about, and being through-hole means it won't be as influenced by the board temperature and will better reflect the ambient temperature
* DC/DC converter: [Texas Instruments TPS55285VALR](https://www.digikey.com/en/products/detail/texas-instruments/TPS55285VALR/28143335)
    * Obviously requires passives as well; see [the WEBENCH design](https://webench.ti.com/power-designer/switching-regulator/customize/9?noparams=0stm32)
    * Designed for 2.5~4.2V input, 3.3V @ 0.5A max output, which should be more than enough for the peripherals we are dealing with
* MicroSD card holder: [Same Sky MSD-4-A](https://www.digikey.com/en/products/detail/same-sky-formerly-cui-devices/MSD-4-A/21796808)
    * No other interface needed for this, since everything runs at 3.3V already and the MCU has a dedicated SDMMC peripheral
    * Does require some passives (pull-ups and ESD protection); discussed below
* Compass: [Texas Instruments TMAG5273C1QDBVR](https://www.digikey.com/en/products/detail/texas-instruments/TMAG5273C1QDBVR/21298832)
    * Basic 3-axis Hall effect IC, should be suitable for use as a compass
    * Also has a built-in temperature sensor, but that's mostly for compensation purposes and we should probably keep our ow external one as a more accurate measure of ambient temperature
    * I2C communication with MCU
* Beeper: [Same Sky CMI-9705-0380-SMT-TR](https://www.digikey.com/en/products/detail/same-sky-formerly-cui-devices/CMI-9705-0380-SMT-TR/10326194)
    * 2~5V magnetic beeper, 2.7kHz, 80dB, internally driven (no driving circuit required)
    * 30mA draw when on, which it won't be most of the time
    * Could easily program the MCU to send "SOS" (… --- …) over and over and suspend other operations (GPS, temperature, etc.) while doing so in order to maximize battery life
* LEDs: [Würth Elektronik 150060RS75000](https://www.digikey.com/en/products/detail/w%C3%BCrth-elektronik/150060RS75000/4489901)
    * Also come in blue (150060**B**S75000) and green (150060**G**S75000)
    * 30mA continuous forward current, but in my experience this is extremely bright, so maybe limit it to 10mA or so and it will be plenty visible, especially with some kind of diffuser
* Fuse: [Yageo JB12F7500R](https://www.digikey.com/en/products/detail/yageo/JB12F7500R/25905663)
    * 750mA fast-blow fuse (SMT)
    * This will be important for protecting the battery in case of short circuit
    * Will have to be replaced by soldering, but really should never blow unless something goes really wrong


## Power-on circuit design
<img src="./Images/power_on_circuit.png" alt="Power-on circuit." width=600>

Notes (beyond those in the image):
* Interrupt for button should be initiated significantly after the device turns on to prevent an unnecessary interrupt when the device first turns on
* Power button (like all buttons) should be debounced with an RC circuit to prevent noise
* Could trigger interrupt on both edges and measure the time in between them, then only shut down if it's greater than some threshold (e.g., 100ms)--this would help prevent accidental shutdown if a button is pressed by accident (e.g., in a pocket or bag)
* Every turn-on should create a new file automatically, but pausing data collection and then resuming it should write to the same file

## Options for stats to display on home screen
Always displayed (top bar):
* Battery life
* GPS position (lat/long w/ hemispheres)
* Compass heading
Selectable stats (pick <?> at a time):
* Average speed since start
* Rolling average speed (select 1min, 5min, 15min, 30min, or 60min; can have multiple of these simultaneously)
* Distance travelled since start
* Elevation gain since start
* Current elevation
* Current ambient temperature

## Prototype sequencing
**First prototype**: Nucleo for MCU + large breakout board
* Prove out basic functionality
* Make sure I understand how to interface with each of the peripherals
**Second prototype**: swap Nucleo for custom MCU board
* Make sure everything still works after making a custom MCU board
**Third prototype**: single small board with everything on it
* Make sure everything still works after integrating it all into a single board
* If all goes well, this will be the final version
**Fourth prototype**: third prototype with updates to fix any issues found during testing
* Fix any issues discovered on third prototype
* This should definitely be the final version (if it's necessary at all)

## First prototype architecture
COTS:
* MCU (https://www.digikey.com/en/products/detail/stmicroelectronics/NUCLEO-U545RE-Q/22106570)
    * Takes care of USB communication and programming and all that for now
Breakout board:
* Use jumpers (https://www.digikey.com/en/products/detail/harwin-inc/M20-9990246/3728226 and https://www.digikey.com/en/products/detail/sullins-connector-solutions/QPC02SXGN-RC/2618262) to connect each subcircuit to 3.3V
    * All the subcircuits can be on the same board, but each one gets connected to power with a jumper so they can be tested one at a time and removed from the circuit if they cause problems
* Display (ZIF connector, passives, pin header)
    * No passives required
    * FPC connector: https://www.digikey.com/en/products/detail/cvilux-usa/CF5018FD0R0-05-NH/15793065
    * Header (10x1): https://www.digikey.com/en/products/detail/amphenol-cs-fci/10129379-910001BLF/7916009
* GPIO (buttons, LEDs, beeper, thermistor, all on one with a pin header)
    * Buttons (x3): https://www.digikey.com/en/products/detail/c-k/PTS526SK15SMTR2-LFS/10056626
    *  Left (up?), right (down?), select/menu = 3 buttons
    * GPS fix LED: https://www.digikey.com/en/products/detail/w%C3%BCrth-elektronik/150060RS75000/4489901
    * Power LED: https://www.digikey.com/en/products/detail/w%C3%BCrth-elektronik/150060BS75000/4489895?s=N4IgTCBcDaIIwFYAMSBsSBCBlA7MlIAugL5A
    * Beeper: https://www.digikey.com/en/products/detail/same-sky-formerly-cui-devices/CMI-9705-0380-SMT-TR/10326194
    * NMOS (x3): https://www.digikey.com/en/products/detail/diodes-incorporated/DMN62D0LFD-7/4402527
    * Thermistor: https://www.digikey.com/en/products/detail/eaton-electronics-division/NRCE104K4050B1KS/16909244
    * Header (10x1): https://www.digikey.com/en/products/detail/amphenol-cs-fci/10129379-910001BLF/7916009
* GPS and compass (with passives, both on the same board for simplicity, add a pin header)
    * GPS UART ferrite: https://www.digikey.com/en/products/detail/murata-electronics/BLM15HD102SN1D/1016162?s=N4IgTCBcDaIEIBkCyBGArACQCIoAxgGUA5FLEAXQF8g
    * GPS and compass bypass caps: any 100nF and 10uF ceramic caps should do
    * GPS antenna connector: https://www.digikey.com/en/products/detail/te-connectivity-amp-connectors/2337019-1/9974052
    * Header (10x1): https://www.digikey.com/en/products/detail/amphenol-cs-fci/10129379-910001BLF/7916009
* MicroSD (should just be the MicroSD slot and a pin header, but check if any passives are necessary)
    * MicroSD slot: https://www.digikey.com/en/products/detail/same-sky-formerly-cui-devices/MSD-4-A/21796808
    * Series resistors (x6): https://www.digikey.com/en/products/detail/yageo/RC0402FR-0722RL/726562
    * Pull-up resistors (x6): https://www.digikey.com/en/products/detail/yageo/RC0402FR-0747KL/726616
    * TVS diodes (x6): https://www.digikey.com/en/products/detail/shenzhen-slkormicro-semicon-co-ltd/SLESD8LE5-0C/28143027
    * Bypass caps: same as GPS + compass board
    * Header (10x1): https://www.digikey.com/en/products/detail/amphenol-cs-fci/10129379-910001BLF/7916009
* Power (DC/DC converter, power-on circuit, RVP, BMIC)
    * A whole bunch of passives for the converter; just base it on the WEBENCH design linked above
    * BMIC: https://www.digikey.com/en/products/detail/analog-devices-inc-maxim-integrated/MAX17303G/17885206
    * BMIC has a few extra components (sense resistor, FETs) that comprise the sensing and protection circuit, so be sure to include those
    * RVP is just a PFET--anything rated to > 500mA will do, which means basically anything will do
    * Power on circuit is described above
    * Power button is the same as all the other buttons
    * Battery thermistor: https://www.digikey.com/en/products/detail/murata-electronics/NCU18XH103E60RB/8323959
    * Battery holder (x2): https://www.digikey.com/en/products/detail/keystone-electronics/254/9646025
    * Fuse: https://www.digikey.com/en/products/detail/yageo/JB12F7500R/25905663
    * Make sure to have several 3.3V and GND pins to power the various other boards

## Power-on circuit and protection
Falstad link: https://is.gd/G4Zwka
* For the logic block, toggling "A" toggles "Y" iff VIN is already high (i.e., circuit is already on), but it does nothing if VIN is not high
* This behavior represents the MCU deciding to shut down or take over for the power button when it turns on
* Switch on the left represents the power button
* Switch on the right represents a short circuit event (causes the fuse to blow)
    * For some reason, it only blows when the left NMOS is turning on the PMOS, but not when the right NMOS is… very odd
    * Had to adjust PMOS beta to 30 to even get that far
    * VIN just drops to 0V as soon as the short happens

## LED and beeper indications
Power LED:
* Slow single blink (something like 1Hz, 1-10% DC) = device on, normal function
* Slow double blink = low battery (< 10%? 20%? depends on battery life)
* Off = device off

GPS LED:
* Off = device off/GPS disabled
* Solid = acquired satellites, not yet fixed/tracking
* Slow single blink = fixed/tracking (normal status)
* Slow double blink = error (lost satellite or other issue)

Beeper:
* Single short beep = power up
* Long (250ms) double beep = low battery (repeats every 10s until user presses select/menu to clear warning)
* Short (100ms) triple-beep = GPS error (also repeats every 10s until cleared)
* SOS (… --- …) = emergency mode, all nonessential features suspended

## References
*This will be reformatted later once a full list of sources is gathered.*
* [STM32 MicroSD interface via SPI](https://deepbluembedded.com/stm32-sd-card-spi-fatfs-tutorial-examples/)
* [STM32 MicroSD interface via SDMMC](https://www.st.com/resource/en/product_training/stm32l4_peripheral_sdmmc.pdf)
* [STM32 MicroSD via SDMMC example](https://deepbluembedded.com/stm32-sdmmc-tutorial-examples-dma/)
* [Display technologies](https://www.fannaldisplay.com/tft-vs-lcd-vs-oled-vs-mini-led.html)
* [Thermistor temperature estimation](https://www.desmos.com/calculator/a13pulddir)
* [GPS integration manual](https://content.u-blox.com/sites/default/files/documents/SAM-M10Q_IntegrationManual_UBX-22020019.pdf)
* [Timing diagram tool](https://wavedrom.com/)