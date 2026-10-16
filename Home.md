# Just OLED

Spectrum, VU bars, the track and a clock on a small OLED, moving with the music on a Volumio player. An audio tap in the player's ALSA chain measures every source, files, radio, streaming, AirPlay and Spotify alike, without touching the sound. The display shows a spectrum or VU bars with the track while music plays, says so while it is paused, shows a clock and date while nothing plays, and tells you when the player boots, restarts and shuts down.

One plugin for the whole family of small OLED modules, monochrome, greyscale and colour, over I2C or SPI: the [[Displays]] page lists every controller and panel the daemon knows, and says which have been verified on a module and which are described from the data sheet.

**Where the project stands.** This wiki is written ahead of the first release. The catalogue, the plugin's shape and the build are in; the tap, the drivers and the pages arrive stage by stage, and nothing is on a panel yet. Pictures of the pages and the wiring drawings follow as they are drawn.

## Start here

| Page | What it is for |
| --- | --- |
| [[Quick-Start]] | Install the plugin, wire the display, see the music. |
| [[Wiring]] | The I2C and SPI wiring on a Raspberry Pi, with a drawing per module. |
| [[Displays]] | Every controller and panel the plugin drives, and what stands behind each entry. |
| [[Settings]] | Every setting on the plugin's page. |
| [[Troubleshooting]] | When nothing shows, when the picture is offset or mirrored, when the bars stand still. |

## How it fits together

```mermaid
flowchart LR
    subgraph Player
        S[Sources: files, radio, streaming, AirPlay, Spotify] --> T[justoledtap, the audio tap in the ALSA chain]
        T --> H[Sound card]
        T --> R[(Ring under /dev/shm: peak, RMS and spectrum per channel)]
        R --> D[just-oled, the display daemon]
        P[Plugin: settings, player state, boot and shutdown] -- control socket --> D
        D -- I2C or SPI --> L[OLED]
    end
```

The tap sits in the chain between the player and the sound card and passes every stream through unchanged; it measures on a thread of its own and publishes the peak, the RMS and a bank of spectrum bands for each channel into a small ring in shared memory. The daemon reads the ring, draws the page the settings ask for, and writes the frame to the panel over I2C or SPI. The plugin tells the daemon the player's state over a Unix socket and hands it the boot, ready, restart and shutdown moments; the daemon runs as a systemd service, so the boot message is on the panel before Volumio itself is up.
