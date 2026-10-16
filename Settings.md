# Settings

The plugin's page is under Settings, Plugins, Installed Plugins, Just OLED. Two sections in this release; the pages, the meter and the standby screen follow in the next.

## Connection

How the OLED is wired and which panel it is.

| Setting | Values | What it does |
| --- | --- | --- |
| Wiring | I2C; I2C, custom; SPI, generic; SPI, Waveshare; SPI, custom | How the module is wired, as the [[Wiring]] page shows. **I2C** is the header bus (GPIO 2 and 3) with the address found automatically. **SPI, generic** is the wiring of mpd_oled and the luma library: CE0, DC on GPIO 24, RST on GPIO 25. **SPI, Waveshare** is the wiring on Waveshare's module pages: CE0, DC on GPIO 25, RST on GPIO 27. The two custom choices show the fields below. |
| Panel | one of the [[Displays]] entries | The controller and pixel size. The list is the daemon's own catalogue, so it names exactly what the shipped binary drives; entries not yet verified on a module say *(described)*. |
| I2C bus number | 0 to 99, default 1 | Custom I2C only. The N of `/dev/i2c-N`: 1 is the header bus, 0 the HAT EEPROM bus (enabled when you save), 3 or more a software bus on the two GPIOs below (written when you save); both take a restart. |
| SDA GPIO, SCL GPIO | 0 to 27, default 2 and 3 | Custom I2C only, for a software bus (bus number 3 or more). |
| I2C address | Automatic, 0x3C, 0x3D | Custom I2C only. Automatic tries 0x3C then 0x3D. |
| SPI bus | 0 to 9, default 0 | Custom SPI only. The B of `/dev/spidevB.C`. |
| Chip select | 0 to 2, default 0 | Custom SPI only. The C of `/dev/spidevB.C`: 0 for CE0 (pin 24), 1 for CE1 (pin 26). |
| Data/command GPIO | 0 to 27 | Custom SPI only. BCM number wired to the module's DC pin. |
| Reset GPIO | 0 to 27 | Custom SPI only. BCM number wired to the module's RST pin. |
| Orientation | Normal, Upside down | Turns the picture for a module mounted the other way up. |
| Detect | button | Reads the I2C bus and says what answers. SPI panels cannot be read. |
| Test display | button | Draws the test picture for a few seconds: a frame, a square in the top-left corner, a diagonal, red-green-blue bars and a black-to-white ramp, so a wrong entry, orientation or colour order is seen at once ([[Troubleshooting]] reads it). |

## Messages

What the display says as the player boots, stands ready, pauses, restarts and shuts down. Each text is two lines separated by `|`.

| Setting | Default | When it shows |
| --- | --- | --- |
| Show boot and shutdown messages | on | Off, the display shows nothing until the player's state arrives, and clears at shutdown. |
| While booting | `Volumio\|booting...` | From the service's start, before Volumio is up, until the plugin says ready. |
| When ready | `Volumio\|ready` | For a few seconds once the plugin has started. |
| While paused | `Paused\|waiting on music` | While the player is paused or stopped. |
| Shutting down | `Volumio\|shutting down` | From the moment Volumio begins to shut down until power goes; the panel is then switched off. |
| Restarting | `Volumio\|restarting` | From the moment Volumio begins to restart. |

## Where the settings live

`/data/configuration/system_hardware/just_oled/config.json`, in Volumio's store format. The daemon reads it at start and again when the page is saved.
