# Troubleshooting

## Electrical and radio

| Problem | Likely cause | Fix |
|---|---|---|
| Nothing works | Flat truck or transmitter batteries, loose plug | Charge, replace, check plugs |
| Steering works, no drive | Hot ESC, broken motor wire, worn motor | Let it cool, check wires, test another motor |
| Stops, then works again | ESC overheating or low battery cut-off | Smaller pinion, charged battery |
| Drives backwards | Motor wires swapped, or throttle reversed | Swap the two motor wires, or reverse the channel |
| Creeps at neutral | Throttle trim | Centre the trim, unplug and reconnect |
| **Steering dies when the servo is loaded** | Servo pulls more power than the ESC gives | Fit a separate BEC. The AE-5 sheet quotes a 2 A supply with 3 A peak |
| Pack too flat after a run | Jumper set to NiMH | Move the jumper to LiPo |

## Drivetrain

| Problem | Likely cause | Fix |
|---|---|---|
| Motor runs, truck does not move | Loose pinion screw, slipper too loose, driveshaft screw out | Check in that order |
| Only one axle drives | Driveshaft screw fallen out or tube stripped | Refit with thread lock, or replace the shaft |
| Clicking under load | Worn ring and pinion, or a cracked cover | Open the axle, check teeth and bearings |
| Grinding in the middle, drive comes and goes | Stripped plastic gear in an AX10 or LCX gearbox | Open it, fit AX31585 or the steel set AX30708 |
| Squeal from the middle | Slipper slipping | Set the spring to 8 mm, check pads |
| Loud whine | Mesh too tight | Reset with one sheet of paper |
| Truck drags and gets hot after an axle rebuild | Ring gear on the wrong side in one axle | Compare with the exploded view in the manual |
| Driveshaft twisted or split | Normal end for plastic shafts under weight and power | New AX31586, or metal shafts |
| Hops and binds on hard ground | Both axles are locked, worse with overdrive | Normal. Drive on loose ground |

## Steering and suspension

| Problem | Likely cause | Fix |
|---|---|---|
| Does not steer on rocks | Weak servo | High-torque servo |
| Turns less one way | Horn a tooth out, or link hitting | Centre the servo, refit the horn |
| Servo saver flexes | Plastic horn AX80006 | Metal horn to match the servo: 23T AX30834, 24T AX30835, 25T AX30836 |
| Steers itself over bumps | Panhard and drag link not parallel or not equal | Set both to the same length |
| Wide turning circle | Normal with locked axles | More steering angle, front overdrive |
| Leans to one side | Uneven preload, bent shaft, air in one shock | Level the collars, rebuild the shock |
| Tips back on climbs | Weight too high or too far back | Battery forward, weight in the front wheels |

## Wrong part turned up?

Most ordering mistakes come from the [three gearboxes and two axle housings](models.md#which-gearbox-and-axles). Check those before you send anything back.

## Sources

Electrical advice follows the fault tables in Axial's manuals. The drivetrain and handling tables are *general* practice applied to this truck.

- Axial manuals: [Jeep Cherokee kit](https://www.axialadventure.com/on/demandware.static/-/Sites-horizon-master/default/dwed9c8e6c/Manuals/AXIC9046-AX90046-Manual-EN.pdf), [Jeep Cherokee RTR](https://www.axialadventure.com/on/demandware.static/-/Sites-horizon-master/default/dw82b8404e/Manuals/AXID9047-AX90047-Manual-EN.pdf), [Trail Honcho RTR](https://www.axialadventure.com/on/demandware.static/-/Sites-horizon-master/default/dwfc38aae6/Manuals/AXID9059-AX90059-Manual-EN.pdf), [Wrangler CRC RTR](https://www.axialadventure.com/on/demandware.static/-/Sites-horizon-master/default/dw2bf00036/Manuals/AXID9060-AX90060-Manual-EN.pdf), [Deadbolt RTR](https://www.axialadventure.com/on/demandware.static/-/Sites-horizon-master/default/dwef463a4d/Manuals/AXID9066-AX90066-Manual-EN.pdf), [UMG10 kit](https://www.axialadventure.com/on/demandware.static/-/Sites-horizon-master/default/dw021e5134/Manuals/AXI90075-Manual-MULTI.pdf), [Raw Builder's Kit](https://www.axialadventure.com/on/demandware.static/-/Sites-horizon-master/default/dw1f3d2d19/Manuals/AXI90104-Manual-EN.pdf), [Raw Builder's Kit V2](https://www.axialadventure.com/on/demandware.static/-/Sites-horizon-master/default/dw60b18715/Manuals/AXI90104V2-Manual-MULTI.pdf), [1955 Ford F-100 RTR](https://www.axialadventure.com/on/demandware.static/-/Sites-horizon-master/default/dw11ddf1e8/Manuals/AXI03001-Manual-MULTI.pdf), [AE-5 ESC sheet](https://www.axialadventure.com/on/demandware.static/-/Sites-horizon-master/default/dw9d98eb8b/Manuals/AX31144-AE5_ESC-Setup-EN.pdf), [AE-5L ESC sheet](https://www.axialadventure.com/on/demandware.static/-/Sites-horizon-master/default/dw85053b5c/Manuals/AX31480-AE5L_ESC-Setup-EN.pdf)
- [Owner reports of broken plastic driveshafts, RC Tech](https://www.rctech.net/forum/crawler-room/371789-axial-shaft-breakage.html) (read as a search summary)
