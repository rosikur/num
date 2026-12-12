## Numpad

# Why

A couple of Days ago I engineered my own keyboard,check it on my profile! So anyways It's only a 75% Keyboard and I LOVE using my Numpad because it's super Useful so I built my own Numpad

# What

It's a Numpad but better than usual mine has 4 extra Macros and RGB LEDs I especially focussed on making the Silkscreen pretty

It looks like this in the ready CAD:

![]()
![assembled case](https://cdn.hackclub.com/01a227f5-bb43-7824-a2eb-4f3e701d4f1d/img_2298.png)

This is the Schematic:

![kicad schematic](https://cdn.hackclub.com/01a227fd-7ad7-73a6-9535-799c06bd413d/image.png)

This is the PCB:

![pcb in kicad](https://cdn.hackclub.com/01a227fe-cac3-72e3-b1e1-0ab5c47cc4d2/image.png)

[![View PCB on KiCanvas](https://user-cdn.hackclub-assets.com/019e9e3b-d4ca-7aca-98cc-340a81b8a567/kicanvas_border_fix.svg)](https://kicanvas.org/?github=https%3A%2F%2Fgithub.com%2Frosikur%2Fnum%2Ftree%2Fmain%2FPCB)

The PCB runs off an Pi Pico (I'm Using a clone with USB c for less Headache) to run the code the Pi must run Micropython by adafruit.
As switches I recommend using the ones with 3 legs as its a headache to make it centered trust me i soldered it for 3 hours and im Still not done.
For the Matrix to work you need switches. We're using 1N4148 Diodes as I alr got like 200.
The Light Emitting Diodes we're using are the SK6812 Mini E (Please do not confuse with the ones without an E)

You can 3d Print the keycaps easily or just order some.

I recommend ordering the PCB in Black.

This is the Order Price off JLC:

![jlc price](https://cdn.hackclub.com/01a22802-db85-7010-84a4-7480e3152a50/screenshot-2026-11-29-165148.png)

# Assembly

- Bend your diodes into the holes solder them
- Solder the LEDs Leg by leg or do it the lazy way with a stencil
- Clik the switches into the holes or solder one leg and try until it looks straight
- Solder the Pi Pico
- Install Micro Python from adafruit
- pull the firmware files on to the pi like a usb stick

## Case

- 3d Print it
- Screw it in
  thats it

# BOM

| Quantity | Component | Est. price | Notes |
| ---: | --- | ---: | --- |
| 24 | SK6812 Mini E LEDs | $4.32 | [Order 100 from AliExpress](https://a.aliexpress.com/_EzjayyQ) |
| 21 | MX style switches | $7.35 | [Order from AliExpress](https://a.aliexpress.com/_EvTeyjk) |
| 21 | 1N4148 diodes | $0.42 | [Order from AliExpress](https://a.aliexpress.com/_EJV2qVC) |
| 21 | MX style keycaps | $4.20 | Source locally or order elsewhere |
| 1 | PCB | $30.00 | Order from JLCPCB |
| 1 | Raspberry Pi Pico or compatible clone | $4.00 | USB-C clone recommended |
|  | **TOTAL** | **$50.29** | Excluding shipping and tax |

Estimated components subtotal: **$50.29 USD** (excluding shipping and tax).  
Machine-readable BOM: [bom.csv](bom.csv)
