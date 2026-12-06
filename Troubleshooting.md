# Troubleshooting

In order of likelihood. The display service's lines are in the journal: `sudo journalctl -u just-oled -b`, prefixed `just-oled:`.

## Nothing on the panel at all

Power first: VCC and GND, 3.3 V unless the module's page says it takes 5 V. An OLED has no backlight; a dead panel and a wrong bus look the same. Then the bus:

```sh
ls /dev/i2c-* /dev/spidev* /dev/gpiochip*
sudo i2cdetect -y 1
```

| What it shows | What it means |
| --- | --- |
| No `/dev/i2c-1` | The I2C bus is not enabled or `i2c-dev` is not loaded; the installer writes both. A restart after the install is needed. |
| No `/dev/spidev0.0` | SPI is not enabled; the installer writes `dtparam=spi=on` into `/boot/userconfig.txt`, which takes a restart. |
| `i2cdetect` shows nothing | SDA and SCL swapped, or on the wrong pins, or the module is on another bus. Four-pin modules print their pins in either order. |
| `3c` or `3d` | An OLED controller answers. If the panel stays dark, the entry or the address is wrong: set the address the scan shows, press Test display. |

The journal says what the daemon did: which device it opened, which entry it drives, or why it is waiting.

## Test display shows something, but wrong

The test picture is made so one look says what is off: a one-pixel frame all round, a small square in the top-left corner, a diagonal from that corner to the opposite one, three bars across the middle in the order red, green, blue from left to right (three greys on a greyscale panel, three blocks on a one-bit panel), and under them a ramp from black at the left to white at the right.

| What you see | What it means |
| --- | --- |
| The frame does not reach one or more edges | The window is too small for the glass: a larger entry of the same controller. |
| The picture fills the top half, the bottom is dark | A 128x32 entry on a 128x64 panel: choose the 128x64 entry. |
| Every other row is drawn, the picture is squashed | A 128x64 entry on a 128x32 panel: choose the 128x32 entry. |
| Two blank columns at one edge and the other edge wrapped | An SH1106 driven as SSD1306: choose the SH1106 entry. |
| The picture shifted two columns | An SSD1306 driven as SH1106: choose the SSD1306 entry. |
| The square is in another corner | Orientation: the module is mounted the other way; set Upside down. A square top-right or bottom-left means the glass is mirrored on one axis, which an entry's remap setting would fix; say so on the issues page with the module's name. |
| Bars blue, green, red | The module's colour order differs from the entry's; say so on the issues page with the module's name. |
| Fine lines missing, or a dim picture on a 256x64 panel | A 4 bpp greyscale panel driven as 1 bpp or the other way round: the entry's Format column on [[Displays]] says which the controller is. |
| The ramp is banded or shows colour fringes | The pixel packing does not match the controller: a near neighbour of the entry chosen. |
| Noise or snow over the whole glass, the module found by Detect and no error in the journal | Garbled data on the I2C wire: the bus runs faster than the controller is rated for. The usual cause is a line left in `/boot/userconfig.txt` by an earlier plugin, mpd_oled's `dtparam=i2c_arm_baudrate=800000` (800 kHz, twice the SSD1306's 400 kHz); mpd_oled's small writes got through, Just OLED's full frames do not. Just OLED never writes that value and keeps its own lines between `# >>> just_oled` marks. Delete the line (`sudo nano /boot/userconfig.txt`), reboot, then pick 400 kHz under [I2C bus speed](Settings#connection) if you want the faster picture. |
| A TFT shows a white or black screen, no picture | The backlight is off or the controller did not start. On a board whose backlight pin is a logic input, `--probe` names the GPIO the daemon drives; on a bare board the BLK or LED pin wants 3.3 V. A black glass with the backlight lit is a wrong DC or reset pin. |
| The whole TFT blinks or dims with every update | The backlight pin is the backlight itself and sits on a GPIO, or on CE0 by way of a seven-pin drawing, or floats next to the clock. Move it to 3.3 V (pin 17 or 1); the [Wiring](Wiring#a-tfts-backlight) page says which boards have which kind of pin. |
| A TFT shows the picture mirrored | The glass scans the other way from the entry's controller: an ILI9341 driven before 0.2.2, or a board of another controller sold under this name; say so on the issues page with the module's name. |
| A TFT shows the picture with a band of noise along one edge, or the frame is short on one side | The entry's window is another glass's of the same controller: a 240x240 or 135x240 entry on a 240x320 glass, or the other way round. Choose the entry of the printed pixel size. |
| A TFT shows a photographic negative: dark frame on a light ground | The glass wants the inversion the other way from its entry: turn on *Invert colours* in the [Connection](Settings#connection) section (0.2.5 and later). An entry is made for one kind of glass; an ST7789 on a glass that is not IPS, as on the 2.4" touch boards sold with that controller, is the other kind. |
| A TFT's colours are wrong while black and white are right: the test picture's bars read blue, green, red | The glass wires red and blue the other way from its entry: turn on *Swap red and blue* (0.2.5 and later). On a negative the bars read cyan, magenta, yellow; set *Invert colours* first. |
| A TFT is landscape when it should be portrait, or the other way | Orientation: 90 and 270 are the quarter turns, in the controller; try the other quarter when the picture is upside down. |

## The bars do not move

The display shows the track but the spectrum sits still, or shows "no audio tap". The tap is not in the player's output chain. Volumio builds the chain at start from every enabled plugin's contribution, so the first start after the install needs a restart; the plugin asks for it. To look:

```sh
grep -c "Just OLED section" /etc/asound.conf   # 1 when the tap is in the chain
ls /dev/shm/justoled.*                         # the ring, while music plays
```

A ring that exists while the bars stand still is a daemon problem: `sudo journalctl -u just-oled -b`.

## The lowest bars are dark on a high-rate stream

Before 0.2.3, on 176.4 kHz and higher: the analyser's FFT window did not follow the sample rate, so its bins were too coarse for the lowest bands and three (at 192 kHz) or six (at 384 kHz) bars at the bass end stayed dark while the stream played. Update the plugin. DSD and DoP were never affected; they are measured by density, not by the FFT.

## The level is not where expected

The tap measures the stream the player hands to the output chain, before Volumio's software volume where that is in use, so the bars follow the recording's level, not the volume knob. With a hardware mixer there is no difference.

## The boot message never gives way

The plugin is installed but turned off. The service is disabled with the plugin, so after the next restart the panel stays dark; until then, turn the plugin on, or uninstall it.

A daemon that started on its own, after an update, a crash or a restart by hand, shows the boot rows only until the plugin's next heartbeat, within fifteen seconds: the plugin notices a daemon it has not seen before and hands it the player's state, fetched from Volumio at that moment.

## The clock is wrong

The daemon reads the player's time zone at start; a time zone changed in Volumio's settings is read at the next start of the service (`sudo systemctl restart just-oled`) or at the next boot.

## A setting or a track change shows only after a stop

Before 0.2.1, on an I2C module at the Pi's 100 kHz: a 128x64 frame takes some 95 ms on that bus, and the daemon took the plugin's commands only in the time a frame left over, which on a moving picture was none. Update the plugin. The bus is still the ceiling for the picture itself: 10 frames a second at 100 kHz, 25 at the 400 kHz the [I2C bus speed](Settings#connection) setting offers.

## Installing a newer version

`volumio plugin install` refuses a plugin that is installed already ("Plugin just_oled already exists"). A newer zip goes in with `volumio plugin update`, from a fresh folder as the install did, the zip outside it:

```sh
mkdir just_oled && cd just_oled
miniunzip ../just_oled-<version>.zip
volumio plugin update
```

It replaces the plugin's folder, runs the installer again and keeps the settings. Once the plugin is in the store, updates come through the Plugins page; the same applies there.

What Volumio does on an update, whichever way it came: it stops the plugin, replaces the files, runs the installer, and then keeps the previous version's code in memory until the player restarts. The display comes back on its own, with the new daemon, as soon as the update finishes (the installer starts the service when the plugin was on). The settings page shows the new version's controls at once, but Save is answered by the previous version's code until the restart; from 0.1.8 on that code saves whatever the page declares, so a control added by an update is kept. Restart the player (`volumio vrestart`, or Reboot in the menu) after an update to have everything new; no full reboot is needed.

## Command line

The daemon answers on the player as the `volumio` user:

```sh
cd /data/plugins/system_hardware/just_oled
scripts/run.sh --list                 # every panel the daemon knows
scripts/run.sh --probe                # the buses and GPIO chips this machine has, and the settings
scripts/run.sh --test                 # the test picture for ten seconds (--hold 0 leaves it up)
scripts/run.sh --say "row 1|row 2"    # a message on the panel for three seconds (--hold S)
scripts/run.sh --ping                 # how the running daemon is, as one line of JSON
scripts/run.sh --version
```

`--probe` lists each `/dev/i2c-N` with the catalogued addresses that answer on it, each `/dev/spidevB.C`, each `/dev/gpiochipN` with its label and which one is the header, and then the settings as the daemon reads them, with `present`, `MISSING`, `answers` or `SILENT` against the device the panel needs. `--test` asks the running daemon for the picture, or, when no daemon runs, opens the panel itself and draws it. `--ping` answers with the panel the daemon drives (or why it cannot), whether the audio ring is live, the phase (`boot`, `ready`, `player`, `message`, `test`, `farewell`), the player's status, the frame rate and the daemon's process id. Both take `--config PATH` and `--socket PATH` when the daemon runs with other than the defaults.
