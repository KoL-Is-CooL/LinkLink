
# LinkLink Mini

_I wanted a nice programming cable and accidentally started a hardware project._

Hi, KoL here :D

I once had the privelege of using these lovely little Tag-Connect probes. You’d poke one into a board, hold it there for a couple of seconds, flash the firmware and move on to the next one. I wanted one for my own projects, so I went to order one.

£68.

I then made the mistake of looking at the adapter.

**Another fifty quid.**
IT IS LITTERALLY A PEICE OF FR-4 WITH 2 CONNECTORS

Anyway, welcome to the GitHub repository for a nice way of saving £118.

## Meet the Pokey Thing

LinkLink Mini is a handheld **3.3 V SWD and UART probe**. Your PCB gets six exposed pads and one little hole. The spring pins, locating pin and detachable cable all live on the bit you keep.

That bit is officially called **the Pokey Thing**. I’m writing the documentation, so I get to decide that.

> [!IMPORTANT]  
> **Rev A1 is a fit-test prototype.** The routed board passes KiCad checks. The pogo pins, printed guide, debugger adapter and reliable cable speed still need bench validation.


## Why is there an Ethernet socket on it?

If your a nerd like me then you have ethernet cables, They are impedance matched, Great for signal integrity and a nice way to carry high speed(ish) signals from the pokey thing to your programmer of choice!

A dedicated adapter connects your debugger to a short, straight-through patch lead. The lead plugs into the top of the Pokey Thing. Six spring contacts underneath carry SWD, UART, ground and a voltage reference to the target.

> [!WARNING]  
> **Never plug LinkLink into Ethernet or PoE equipment.** The 8P8C jack uses a custom pinout. A1 is passive and provides no isolation, level shifting or target power. Use compatible 3.3 V logic and power the target separately.

## How mini is Mini?

Someone asked if I could fit this on a board with **VERY** little space left, I allready had the normal version of LinkLink i made ages ago therefore i made the mini! (The nano version or normal version does not exist on github yet :/)

The six 0.90 mm pads sit on a **1.27 mm grid**. The pads and hole occupy **4.91 × 2.17 mm** before routing and mechanical clearances.

## Adding LinkLink to your board

1.  Copy [MiniTarget.kicad_mod](Mini.pretty/MiniTarget.kicad_mod) into a KiCad footprint library and place it on the front of the target.
2.  Keep the six pads exposed and free of solder paste. Leave the 1.00 mm guide hole unplated and clear of copper on every layer.
3.  Reserve room for the probe nose and clearance behind the hole for the guide pin. A single round pin allows rotation, so the proposed housing also registers against a straight board edge.
4.  Before committing a board run, check the fit on a test coupon. The proposed edge sits 1.50 mm above the top row of pad centres.

That last step is worth doing. A round pin in a round hole makes a surprisingly good hinge.

### Pinout

**TX and RX are named from the target’s point of view.** I’ve written this down for the benefit of future me, who will still swap them at least once.

Viewed from above the target, with the guide hole on the right. Looking directly at the probe tips mirrors this view.

1 · SWCLK

3 · SWDIO

5 · VTREF

Bottom

2 · GND

4 · TX

6 · RX

8P8C contact


The metal guide is grounded at J2.7 on the probe. The target gets its electrical ground through pad 2. There is no reset line on A1.

## Building the Pokey Thing Normal
(Add somthing here)

## Building the Pokey Thing Mini
(Add somthing here)

## Has it actually flashed anything yet?

LinkLink Nomal - **Yes and works well :D**
LinkLink Mini - **Not yet.**  (rev0 on the way)
LinkLink Nano - **Does Not Exist**


## I’ve think there's an issue
submit an issue
## I’ve know there's an issue
submit an issue


## Licence

An open hardware release is planned. The licence for this draft has yet to be selected.

----------

If this ends up on a board you’ve made, I’d love to see a photo. Especially if you've made it in a cool/weird way

— KoL :)
