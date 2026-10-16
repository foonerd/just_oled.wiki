# Screens

What the panel shows, page by page, as the daemon draws it. One sheet per panel class; the layout follows the panel's height and width, so every entry on [[Displays]] gets the sheet of its class. The pictures are the daemon's own frames (`just-oled --render`), each panel pixel drawn as a square.

The pages, in the order they come in the player's life: **boot** (from power-on until Volumio is up), **ready** (a moment after the plugin starts), **playing** (the title, the artist where there is room, the spectrum bars from the audio tap), **playing without the tap** (the bars' place says so), **paused**, **standby** (the time; the panel goes dark after half an hour of nothing), **farewell** (shutdown or restart, then the panel is switched off) and the **test picture** the settings page draws on request. The texts are on the plugin's settings page under [messages](Settings#messages).

## 128 x 64, monochrome

The 0.96" and 1.3" modules (SSD1306, SSD1309, SSD1315, SH1106), the most common panels.

![Pages on a 128x64 monochrome panel](images/screens/128x64-mono-sheet.png)

## 128 x 32, monochrome

The 0.91" strips (SSD1306, SSD1305): one row of text and the bars.

![Pages on a 128x32 monochrome panel](images/screens/128x32-mono-sheet.png)

## 256 x 64, greyscale

The 2.42" to 3.12" wide panels (SSD1322, SSD1362, SH1122): forty bars beside the time and format, sixty-four with the title alone.

![Pages on a 256x64 greyscale panel](images/screens/256x64-grey-sheet.png)

## 128 x 128, colour

The 1.5" square colour module (SSD1351), and the 1.5" greyscale and 1.12" monochrome squares (SSD1327, SH1107) in their own levels: the clock pixel-doubled, the bars in colour where the panel has it.

![Pages on a 128x128 colour panel](images/screens/128x128-rgb-sheet.png)

## 96 x 64, colour

The 0.95" colour module (SSD1331).

![Pages on a 96x64 colour panel](images/screens/96x64-rgb-sheet.png)

## Colour

On a colour panel the title is white, the second row grey, the bars green with an amber top band and a red peak mark. A greyscale panel shows the same shapes in its sixteen levels, a one-bit panel in white; the daemon folds the colours, nothing is drawn twice.
