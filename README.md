# ESP32 ESP-NOW RC car (master)

Firmware for the car side of an RC car. The ESP32 receives joystick data over ESP-NOW, then drives a DC motor and a steering servo.

It works with [esp32-espnow-slave](https://github.com/nhathoangbui123/esp32-espnow-slave).

## Wiring

| Signal | ESP32 GPIO |
|---|---|
| Direction left, right | 4, 5 |
| Motor PWM | 32 |
| Steering servo | 18 |

## Settings

Copy the example file, then fill in your own values. `secrets.h` is ignored by Git.

```bash
cp main/secrets.example.h main/secrets.h
```

Set the receiver MAC address in `main/espnow_basic_config.h`:

```c
#define MY_RECEIVER_MAC {0x12, 0x34, 0x56, 0x78, 0x9A, 0xBC}
```

This must be the MAC address of the car board. Use the same data structure and channel on both boards.

## Requirements

- ESP-IDF v4.x. The code uses older driver APIs.

## Build and flash

```bash
idf.py set-target esp32
idf.py build
idf.py -p PORT flash monitor
```
