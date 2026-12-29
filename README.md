# 3D-Printed Nerf Gun

A fully automatic foam-dart blaster in a bullpup layout, designed from scratch in SolidWorks and 3D printed. It fired darts 40% further than a shop-bought Nerf blaster.

![The finished build](images/build.jpg)

*The build with its battery cover off, showing the 3S battery and the two flywheels.*

## How it works

1. **Rev trigger:** spins two flywheels on either side of the barrel.
2. **Pusher trigger:** runs a geared motor that turns a drive wheel.
3. **Scotch yoke:** a pin on the drive wheel slides in a curved yoke, turning rotation into a back-and-forth stroke. Each turn pushes one dart from the magazine into the flywheels.
4. **Flywheels:** grip the dart and launch it down the barrel. Holding the pusher trigger keeps the cycle going, which makes it fully automatic.

The motors run from a 3S LiPo battery. The push buttons switch the motors directly, so there is no microcontroller or motor driver.

<img src="images/cad-assembly.png" width="420" alt="CAD view of the assembly">

*SolidWorks assembly.*

## Files

```
cad/      SolidWorks parts used in the final assembly
print/    STL files for printing
images/   Build photo and CAD views
```

![Printed parts](images/printed-parts.png)

The magazine and motors are bought or downloaded parts, so their files are not included.

## Building one

- Print one of each file in `print/`.
- You also need two flywheel motors with flywheels, an N20 geared motor, two push buttons, a 3S LiPo battery, a compatible dart magazine and screws.
- LiPo batteries can catch fire if they are shorted or over-discharged, so fit a fuse and disconnect the battery when it is not in use.
- Wear eye protection, and never aim at faces or animals.

## Credits

Designed and built by Yasaswi Malladi.
