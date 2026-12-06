# Marvel OLED Clock

A tiny desk clock for a 128×32 OLED that shows the time, date and room temperature. Touch the sensor and it plays a Marvel-style animation. The last animation is a pair of soft rounded-square **eyes** that look around, blink and go through eight emotions for about 45 seconds.

> Fan project, made for learning and fun. Not affiliated with, endorsed by or sponsored by Marvel or Disney. See the [disclaimer](#disclaimer).

![Simulated frames of the eyes animation showing each emotion](docs/eyes-emotions-preview.png)

*Simulated frames of the eyes animation, rendered on a PC. Replace this with a photo or GIF of your own build.*

## Features

- 12-hour clock with seconds, AM/PM, weekday and date, from a DS3231 RTC
- Room temperature from a DHT11, read every 2 s. If a read fails, the last good value stays on screen
- Touch sensor cycles through 7 animations: each touch plays the next one, then it starts over
- Eyes animation with 8 emotions: neutral, happy, surprised, angry, sad, love, wink and sleepy
- I2C runs at 400 kHz for smoother animation

## Hardware

| Part | Notes |
|---|---|
| Arduino-compatible board | Any board with I2C and two free digital pins. Pin names below use Uno/Nano numbering |
| SSD1306 OLED, 128×32, I2C | Default address `0x3C` |
| DS3231 RTC module | I2C, shares the bus with the OLED |
| DHT11 temperature/humidity sensor | Data pin on D9 |
| Touch sensor module | Any digital module that outputs HIGH when touched, e.g. TTP223. Output on D12 |

## Wiring

| Module | Pin | Board |
|---|---|---|
| OLED | VCC / GND | 5 V (or 3.3 V, check your module) / GND |
| OLED | SDA / SCL | SDA / SCL (A4 / A5 on Uno and Nano) |
| DS3231 | VCC / GND | 5 V (or 3.3 V, check your module) / GND |
| DS3231 | SDA / SCL | same SDA / SCL as the OLED |
| DHT11 | VCC / GND | 5 V / GND |
| DHT11 | DATA | D9 |
| Touch sensor | VCC / GND | 5 V (or 3.3 V, check your module) / GND |
| Touch sensor | OUT | D12 |

The OLED and the RTC share the same two I2C wires. They use different addresses (`0x3C` and `0x68`), so they don't clash.

## Libraries

Install these from **Sketch → Include Library → Manage Libraries** in the Arduino IDE:

| Library | Author |
|---|---|
| Adafruit GFX Library | Adafruit |
| Adafruit SSD1306 | Adafruit |
| RTClib | Adafruit |
| DHT11 | Dhruba Saha |

`Wire` comes with the Arduino core.

## Getting started

1. Wire everything as shown above.
2. Install the libraries.
3. Open `marvel_clock/marvel_clock.ino` in the Arduino IDE.
4. Select your board and port.
5. **First time only:** set the RTC, see below.
6. Upload. You should see the splash screen, then the clock.

### Setting the clock

The DS3231 keeps its time on its backup battery, so you only set it once.

1. In `setup()`, remove the `//` in front of `rtc.adjust(DateTime(F(__DATE__), F(__TIME__)));`
2. Upload. The RTC is now set to the time the sketch was compiled.
3. Put the `//` back and **upload again**. If you skip this, the clock resets to the compile time every time the board restarts.

## Animations

Touch the sensor to play the next animation. They play in this order:

| # | Animation | What you see | Approx. length |
|---|---|---|---|
| 1 | Arc Reactor | A glowing ring pulses outward and back, "ARC REACTOR ONLINE" | 2 s |
| 2 | Iron Man HUD | Corner brackets and a scan line, "SUIT ONLINE" | 1 s |
| 3 | Avengers Assemble | "AVENGERS ASSEMBLE!" typed out letter by letter | 2.5 s |
| 4 | Spider-Man | A web grows from the top corners | 1.5 s |
| 5 | Thor | A flashing lightning bolt | 1 s |
| 6 | Captain America | A shield with a star grows in the middle | 1.5 s |
| 7 | Eyes | Rounded-square eyes with 8 emotions | 45 s |

The first six use `delay()`, so the clock freezes while they play. Touching the sensor again during the eyes animation ends it early.

### Eyes and emotions

The eyes wake up, look around, blink at random and move through this playlist, then close.

| Emotion | Time | What it looks like |
|---|---|---|
| Neutral | 7 s | Looks around and blinks |
| Happy | 5 s | Smiling `^ ^` eyes that bounce |
| Surprised | 3.5 s | Big wide eyes, no blinking |
| Neutral | 3 s | Looks around again |
| Angry | 5 s | Slanted brows and a little shake |
| Sad | 5.5 s | Droopy brows, looking down |
| Love | 5.5 s | Beating hearts |
| Wink | 3.5 s | Smile, then the left eye winks |
| Sleepy | 7 s | Heavy lids, floating `z Z`, then the eyes close |

Total: 45 s. Each emotion fades into the next by easing the eye shape, so there are no hard cuts.

## Customising

Everything below is near the top of `marvel_clock.ino`, or at the top of the eyes section.

| What | Where | Default |
|---|---|---|
| OLED I2C address | `OLED_ADDRESS` | `0x3C` |
| Touch sensor pin | `TOUCH_PIN` | `12` |
| DHT11 pin | `DHT11 dht11(9);` | `9` |
| Temperature refresh | `DHT_INTERVAL` | `2000` ms |
| Order and length of emotions | `EYES_PLAYLIST` | 45 s total |
| Eye size and roundness | `EYE_W`, `EYE_H`, `EYE_R` | `30`, `24`, `8` |
| How far the eyes look around | `LOOK_X`, `LOOK_Y` | `14`, `4` px |

To change the eyes routine, edit `EYES_PLAYLIST`. For example, to make the angry emotion 8 s long, change `{ E_ANGRY, 5000 }` to `{ E_ANGRY, 8000 }`. The total run time is worked out from the playlist.

To add your own animation:

1. Write a `void animMyThing()` function that draws frames with `display`.
2. Add `case 7: animMyThing(); break;` in `runMarvelAnimation()`.
3. Increase `TOTAL_ANIMS` by one.

## Troubleshooting

| Problem | Try this |
|---|---|
| Blank screen, `OLED init failed` in the Serial Monitor | Check SDA/SCL wiring. If the module uses `0x3D`, change `OLED_ADDRESS` |
| `RTC ERROR!` on the display | Check the DS3231 wiring and that it shares SDA/SCL with the OLED |
| Wrong time or date | Set the RTC as described in [Setting the clock](#setting-the-clock) |
| Time resets after every restart | The `rtc.adjust(...)` line is still active, comment it out and upload again |
| Temperature stays `0.0` | Check the DHT11 data wire on D9 and that the DHT11 library is installed |
| Touch does nothing | Check the touch module output goes to D12 and goes HIGH when touched |

## Project structure

```
marvel-oled-clock/
├── marvel_clock/
│   └── marvel_clock.ino      # the sketch (folder name must match the .ino name)
├── docs/
│   └── eyes-emotions-preview.png
├── LICENSE
└── README.md
```

## Disclaimer

Marvel, Iron Man, Avengers, Spider-Man, Thor, Captain America and related names, characters and catchphrases are trademarks of their respective owners. This is an unofficial fan project that contains only original code and simple shapes and text drawn on a small OLED. It includes no Marvel artwork or other assets.

## License

[MIT](LICENSE)
