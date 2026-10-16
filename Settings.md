# Settings

The plugin's page is under Settings, Plugins, Installed Plugins, Just OLED. Two sections in this release; the pages, the meter and the standby screen follow in the next.

## Connection

How the OLED is wired and which panel it is.

| Setting | Values | What it does |
| --- | --- | --- |
| Bus | I2C, SPI (4-wire) | The bus the module hangs on. The I2C fields show for I2C, the SPI fields for SPI. |
| Panel | one of the [[Displays]] entries | The controller and pixel size. The list is the daemon's own catalogue, so it names exactly what the shipped binary drives; entries not yet verified on a module say *(described)*. |
| I2C bus number | 0 to 99, default 1 | The N of `/dev/i2c-N`. Bus 1 is the Pi's header bus. |
| I2C address | Automatic, 0x3C, 0x3D | Automatic tries 0x3C then 0x3D. |
| SPI bus | 0 to 9, default 0 | The B of `/dev/spidevB.C`. |
| Chip select | 0 to 2, default 0 | The C of `/dev/spidevB.C`: 0 for CE0 (pin 24), 1 for CE1 (pin 26). |
| Data/command GPIO | 0 to 27, default 25 | BCM number wired to the module's DC pin. |
| Reset GPIO | 0 to 27, default 27 | BCM number wired to the module's RST pin. |
| Orientation | Normal, Upside down | Turns the picture for a module mounted the other way up. |
| Detect | button | Reads the I2C bus and says what answers. SPI panels cannot be read. |
| Test display | button | Draws a frame, the corners and the panel's name for a few seconds, so a wrong entry is seen at once. |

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
