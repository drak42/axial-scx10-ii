# Gearing and Motors

![Final drive by pinion](images/gearing.svg)

## Chart

Final drive ratio, motor turns for one wheel turn. **All SCX10 II gearboxes use this chart.**

| Spur | 12T | 13T | 14T | 15T | 16T | 17T | 18T |
|---|---|---|---|---|---|---|---|
| **56T** | 45.50 | 42.00 | 39.00 | 36.40 | 34.13 | 32.12 | 30.33 |
| **60T** | 48.75 | 45.00 | 41.79 | 39.00 | 36.56 | – | – |

Axial prints this chart in the Cherokee RTR, Trail Honcho, Wrangler, Deadbolt and F-100 manuals, and the numbers were checked by calculation. Axial leaves the two boxes marked – empty.

**Formula:** spur ÷ pinion × 2.60 (gearbox) × 3.75 (axle)

## Why Axial's 40.44 figure is not used

Axial's product pages and press releases give a stock ratio of **40.44:1** for the 15T/56T kits. The tooth counts do not support it:

| Step | Teeth | Ratio |
|---|---|---|
| Spur and pinion | 56 / 15 | 3.73 |
| Gearbox, first stage | 36 / 18 | 2.00 |
| Transfer case | 26 / 20 | 1.30 |
| Axle | 30 / 8 | 3.75 |
| **Total** | | **36.40:1** |

- SSD's page for its 2-speed kit also says the stock first stage is 2:1.
- Axial's own chart gives 36.40 for 15T/56T.
- The same 40.44 figure is quoted for the Wrangler and Deadbolt, which have 13T pinions and work out at 42.00:1.

This is a calculation, not a measurement. **To check your truck:** mark the spur and a wheel, turn the spur by hand and count its turns for one turn of the wheel. It should be close to **9.75**. Multiply that by spur ÷ pinion.

## Choosing a pinion

| Use | Pinion with 56T | Why |
|---|---|---|
| Slow rock crawling | 12T or 13T | More control, cooler motor |
| General trail | 13T to 15T | Stock range |
| Faster trail driving with a 35T or 55T motor | 15T to 17T | More wheel speed. Check motor heat |

*General* advice. After any change, run for five minutes and feel the motor. If you cannot keep a finger on it, fit a smaller pinion.

Axial's advice for wet and muddy running is to go to a **smaller pinion or larger spur** (*Axial*).

## Overdriving the front axle

Fitting 27T/8T gears (AXI332001) in the **front axle only** makes the front wheels turn about **11% faster** than the rear (*worked out*; Axial says 12%). The front pulls the truck round tighter and up climbs.

- On the SCX10 II it also needs the 6-bolt locker, AXI232002.
- It strains the drivetrain on hard, grippy ground. It suits dirt and rock.
- Never fit it to the rear axle only.

## Motors and speed controls

| Item | Limit or value | Source |
|---|---|---|
| Motor size | 540 | Axial |
| Stock RTR motor | 35T brushed, AX31312 | Axial |
| Option motors | 20T, 27T and 55T brushed; 35T and 55T rebuildable | Axial |
| AE-5 and AE-5L motor limit | **12T on 2S, 18T on 3S** | Axial |
| AE-5 and AE-5L battery | 2–3S LiPo or 5–9 cell NiMH | Axial |
| Kit recommendation | 540-size four-pole brushless | Axial |

A higher turn number is slower and has more control. **55T suits pure crawling; 35T is the all-round choice.** The AE-5 is a brushed controller, so a brushless motor needs a different ESC.

## Two-speed

Only the **transfer case gearbox** (Cherokee kit and UMG10 kit) was designed for a second speed. Axial's own set was AX31440, now discontinued. Aftermarket sets give 2:1 in low and about 1.1:1 in high:

| Pinion, 56T spur | Low (2.00:1) | High (1.08:1, SSD) |
|---|---|---|
| 13T | 42.00 | 22.68 |
| 15T | 36.40 | 19.66 |

You also need a shift servo and a third radio channel. Shift at a standstill or very low speed.

## Sources

- Axial manuals: [Jeep Cherokee kit](https://www.axialadventure.com/on/demandware.static/-/Sites-horizon-master/default/dwed9c8e6c/Manuals/AXIC9046-AX90046-Manual-EN.pdf), [Jeep Cherokee RTR](https://www.axialadventure.com/on/demandware.static/-/Sites-horizon-master/default/dw82b8404e/Manuals/AXID9047-AX90047-Manual-EN.pdf), [Trail Honcho RTR](https://www.axialadventure.com/on/demandware.static/-/Sites-horizon-master/default/dwfc38aae6/Manuals/AXID9059-AX90059-Manual-EN.pdf), [Wrangler CRC RTR](https://www.axialadventure.com/on/demandware.static/-/Sites-horizon-master/default/dw2bf00036/Manuals/AXID9060-AX90060-Manual-EN.pdf), [Deadbolt RTR](https://www.axialadventure.com/on/demandware.static/-/Sites-horizon-master/default/dwef463a4d/Manuals/AXID9066-AX90066-Manual-EN.pdf), [UMG10 kit](https://www.axialadventure.com/on/demandware.static/-/Sites-horizon-master/default/dw021e5134/Manuals/AXI90075-Manual-MULTI.pdf), [Raw Builder's Kit](https://www.axialadventure.com/on/demandware.static/-/Sites-horizon-master/default/dw1f3d2d19/Manuals/AXI90104-Manual-EN.pdf), [Raw Builder's Kit V2](https://www.axialadventure.com/on/demandware.static/-/Sites-horizon-master/default/dw60b18715/Manuals/AXI90104V2-Manual-MULTI.pdf), [1955 Ford F-100 RTR](https://www.axialadventure.com/on/demandware.static/-/Sites-horizon-master/default/dw11ddf1e8/Manuals/AXI03001-Manual-MULTI.pdf), [AE-5 ESC sheet](https://www.axialadventure.com/on/demandware.static/-/Sites-horizon-master/default/dw9d98eb8b/Manuals/AX31144-AE5_ESC-Setup-EN.pdf), [AE-5L ESC sheet](https://www.axialadventure.com/on/demandware.static/-/Sites-horizon-master/default/dw85053b5c/Manuals/AX31480-AE5L_ESC-Setup-EN.pdf)
- [Axial: understanding gearing](https://www.axialadventure.com/axi-blog-archive-understanding-gearing.html)
- [SSD 2-speed conversion](https://amainhobbies.com/ssd-rc-scx10-ii-2speed-transmission-conversion-kit-ssd00131/p537162)
- [Axial 27/8 overdrive gears](https://www.axialadventure.com/product/AXI332001.html)
