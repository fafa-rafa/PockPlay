# Wiring guide

## Core parts

```
ESP32-C3 SuperMini
 ├─ 3V3  ── OLED VCC
 ├─ GND  ── OLED GND, button GNDs, buzzer GND
 ├─ GPIO5 ── OLED SDA
 ├─ GPIO6 ── OLED SCL
 ├─ GPIO3 ── UP button ── GND
 ├─ GPIO4 ── DOWN button ── GND
 └─ GPIO10 ── buzzer (+), buzzer (-) to GND
```

Buttons use the internal pull-ups, so no resistors are needed.

## IR LED for TV-B-Gone (GPIO7)

### 5 mm IR LED

```
GPIO7 ── 1k ── base (NPN: 2N2222 / S8050 / BC337)
                emitter ── GND
                collector ── IR LED cathode
5V ── 47-68 ohm ── IR LED anode
```

### 3 W IR LED

```
GPIO7 ── 100 ohm ── gate (N-MOSFET: AO3400 / IRLML6344)
                    gate ── 10k ── GND
                    source ── GND
                    drain ── IR LED cathode
5V ── ~8 ohm 1 W (about 350 mA at 5 V) ── IR LED anode
220-470 uF capacitor across 5V and GND near the LED
```

Check your LED's forward voltage and recalculate if needed: `R = (supply - Vf - 0.1) / 0.35`. Do not stare into a 3 W IR LED at close range.

## Battery power

```
LiPo ── TP4056 (with protection) ── switch ── SuperMini 5V pin
```

- Use a 500 mAh cell with the charge current lowered to about 250 mA (Rprog = 4.7 kOhm).
- Never plug USB into the SuperMini while the battery is connected. Flip the switch off first.
- Check connector polarity before plugging in the battery.
