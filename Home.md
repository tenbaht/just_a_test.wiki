Welcome to the just_a_test wiki!

For Linux: required lines in /etc/udev/rules.d/99-stlink.rules:

```
# ST-Link/V2 programming adapter

# ST-Link V1
#SUBSYSTEM=="usb", ENV{DEVTYPE}=="usb_device",
ATTR{idVendor}=="0483", ATTR{idProduct}=="3744", MODE="0666", GROUP="plu

# ST-Link/V2, the china adapter with the green plastic housing
#SUBSYSTEM=="usb", ENV{DEVTYPE}=="usb_device", ATTR{idVendor}=="0483", A
ATTR{idVendor}=="0483", ATTR{idProduct}=="3748", MODE="0666", GROUP="plu
```

The pinout of the SWIM connector P3 on my STM8S103 breakout board fits the
pinout of the flash tool in the metal housing perfectly:

| Signal | SWIM connector P3 | Baite ST-Link | Metal ST-Link
| ------ | :---------------: | :-----------: | :-----------:
| 3V3    | 1                 |  2            |  7
| SWIM   | 2                 |  5            |  5
| GND    | 3                 |  7            |  3
| NRST   | 4                 |  9            |  1


The Discovery boards made by ST all feature a ST-Link interface as well, but
only the Discovery STM8S105 supports the SWIM protocol. The Discovery
STM32F0308 implements SWD only and is not usable for the STM8:

|Pin out CN3    | SWD
|-----------    | --------------
|1              | ? detect oder so?
|2              |JTCK/SWCLK
|3              |GND
|4              |JTMS/SWDIO
|5              |NRST
|6              |SWO

