# PockPlay

> A pocket game console and IR remote killer for the **ESP32-C3 SuperMini**, built around a **0.96" OLED** and just **two buttons**.

**Games:** CalcDodger · Dino Run · Pong · Frogger · Flappy · Snake · Breakout
**Tool:** TV-B-Gone (USA/Canada and Europe/Asia code sets)

High scores are saved to flash. The UI has an animated boot splash, a smooth-scrolling menu and a CRT switch-off transition when a game starts.

**[Download the latest release](../../releases/latest)** and flash it without installing anything (see [Flash a release](#flash-a-release)).

---

## Contents

- [What you need](#what-you-need)
- [Wiring](#wiring)
- [Flash a release](#flash-a-release)
- [Build from source](#build-from-source)
- [Controls](#controls)
- [Power](#power)
- [License and credits](#license-and-credits)

---

## What you need

| Part | Notes |
|---|---|
| ESP32-C3 SuperMini | any clone works |
| SSD1306 OLED, 0.96", I2C | 128x64, address `0x3C` |
| 2 push buttons | UP and DOWN |
| Passive buzzer | optional |
| IR LED + driver parts | only for TV-B-Gone, see [docs/wiring.md](docs/wiring.md) |

## Wiring

| Part | Pin |
|---|---|
| OLED SDA | GPIO5 |
| OLED SCL | GPIO6 |
| UP button | GPIO3 to GND |
| DOWN button | GPIO4 to GND |
| Buzzer | GPIO10 to GND |
| IR LED driver | GPIO7 |

Full diagrams, including a 3 W IR LED setup, are in [docs/wiring.md](docs/wiring.md).

## Flash a release

1. Download `PockPlay_V2_1.ino.merged.bin` from the [Releases](../../releases) page.
2. Open a web flasher in Chrome or Edge (for example the Adafruit ESP Web Tools page) and connect the board.
3. Flash the file at address **`0x0`**.

Or with esptool:

```bash
pip install esptool
esptool.py --chip esp32c3 --port COM5 write_flash 0x0 PockPlay_V2_1.ino.merged.bin
```

If it can't connect, hold **BOOT** while plugging in USB.

## Build from source

1. Install the Arduino IDE and the **ESP32 core 3.x**.
2. Install the libraries **Adafruit SSD1306** and **Adafruit GFX**.
3. Open `PockPlay_V2_1/PockPlay_V2_1.ino`, choose **ESP32C3 Dev Module** and upload.

## Controls

**Menu:** UP / DOWN scroll, press **both** to start a game.
**In a game:** hold **both** for about 0.7 s to return to the menu.

| Game | UP | DOWN |
|---|---|---|
| CalcDodger | top lane | bottom lane |
| Dino Run | jump | duck / fast fall |
| Pong | paddle up | paddle down |
| Frogger | hop forward | hop back |
| Flappy | flap | dive |
| Snake | turn left | turn right |
| Breakout | paddle up | paddle down |
| TV-B-Gone | USA/Canada codes | Europe/Asia codes |

## Power

Use a 1S LiPo through a TP4056 protection module to the 5V pin, with a switch in between. Never plug USB into the SuperMini while the battery is connected. Details are in [docs/wiring.md](docs/wiring.md).

## License and credits

The TV-B-Gone code database (`tvbgone_codes.h`) comes from the [Adafruit TV-B-Gone kit](https://github.com/adafruit/TV-B-Gone-kit) by Mitch Altman and Limor Fried, licensed [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). Because of the share-alike term, this project uses the same license (see [LICENSE](LICENSE)).

Please use TV-B-Gone on your own devices or where people won't mind.
