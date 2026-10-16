# Wiring

Two ways to hang an OLED on a Raspberry Pi: four wires for I2C, seven for SPI. Wire the Pi end once, to the convention below, and only ever change the module end. Every module's drawing on this page uses the same Pi pins, so one labelled lead serves the whole bench.

**Voltage.** The Pi's GPIO are 3.3 V and not 5 V tolerant. Power a module from 3.3 V (pin 1 or 17) unless its own page states a regulator and level shifter; a few modules are 3.3 V only and a 5 V supply damages them. The drawings print the voltage on the wire.

## I2C: four wires

```mermaid
flowchart LR
    subgraph Pi["Raspberry Pi 40-pin header"]
        P1["pin 1 · 3V3"]
        P3["pin 3 · GPIO 2 · SDA1"]
        P5["pin 5 · GPIO 3 · SCL1"]
        P6["pin 6 · GND"]
    end
    subgraph OLED["OLED module"]
        VCC
        SDA
        SCL
        GND
    end
    P1 --- VCC
    P3 --- SDA
    P5 --- SCL
    P6 --- GND
```

| Module pin (as printed) | Raspberry Pi | BCM | Header pin |
| --- | --- | --- | --- |
| VCC (VDD, 3V3) | 3.3 V | | 1 |
| GND | GND | | 6 |
| SDA (DIN on a Waveshare board in I2C mode) | SDA1 | GPIO 2 | 3 |
| SCL (CLK on a Waveshare board in I2C mode) | SCL1 | GPIO 3 | 5 |

Four-pin modules print the pins in either order, `GND VCC SCL SDA` or `VCC GND SCL SDA`: read the board, not the neighbour's. Volumio's own boot configuration enables this bus (`dtparam=i2c_arm=on`); the installer adds it where it is missing.

A module whose Waveshare-style seven-pin header is set to I2C by its solder resistors (BS0/BS1, R1/R2 or two 0R jumpers; see the module's page) connects DIN to SDA and CLK to SCL; CS and DC are left open or tied as the module's page says, and DC usually chooses the address, 0x3C low, 0x3D high.

## SPI: seven wires

```mermaid
flowchart LR
    subgraph Pi["Raspberry Pi 40-pin header"]
        P1["pin 1 · 3V3"]
        P6["pin 6 · GND"]
        P19["pin 19 · GPIO 10 · MOSI"]
        P23["pin 23 · GPIO 11 · SCLK"]
        P24["pin 24 · GPIO 8 · CE0"]
        P22["pin 22 · GPIO 25"]
        P13["pin 13 · GPIO 27"]
    end
    subgraph OLED["OLED module"]
        VCC
        GND
        DIN
        CLK
        CS
        DC
        RST
    end
    P1 --- VCC
    P6 --- GND
    P19 --- DIN
    P23 --- CLK
    P24 --- CS
    P22 --- DC
    P13 --- RST
```

| Module pin (as printed) | Role | Raspberry Pi | BCM | Header pin |
| --- | --- | --- | --- | --- |
| VCC | power | 3.3 V | | 1 |
| GND | ground | GND | | 6 |
| DIN, D1, SDA, MOSI, SI | data | MOSI | GPIO 10 | 19 |
| CLK, D0, SCL, SCK | clock | SCLK | GPIO 11 | 23 |
| CS | chip select | CE0 | GPIO 8 | 24 |
| DC, D/C | data / command | | GPIO 25 | 22 |
| RST, RES | reset | | GPIO 27 | 13 |

This is the mapping printed on the Waveshare module pages and on Seeed's SPI OLED pages; a module wired from those pages needs no setting changed. The settings page lets DC and RST move to other GPIOs and CS to CE1 (GPIO 7, pin 26). Users coming from mpd_oled, whose defaults were DC 24 and RESET 25, either rewire two pins or set the two GPIO numbers on the settings page.

SPI needs `dtparam=spi=on`; the installer writes it into `/boot/userconfig.txt` where it is missing and the plugin asks for the restart.

## Per module

One drawing per catalogue entry, with the module's pins as the vendor prints them, follows here as the drawings are generated from the catalogue. Until then, the two tables above and the module's own page are the reference.

## A PC

On an x86 player the plugin works with a USB I2C adapter that gives a `/dev/i2c-N` (a CH341A board, for one). Set the bus number on the settings page to the adapter's; no boot configuration is written on a PC. SPI modules need a Pi.
