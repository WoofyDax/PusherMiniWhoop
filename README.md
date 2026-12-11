# PusherMiniWhoop

A pusher-style mini whoop built on a 3D-printed frame, using parts from an IronQuad / BetaFPV drone.

![The assembled PusherMiniWhoop held in one hand](images/drone.jpg)

## What it is

In a pusher whoop the propellers sit **under** the motors and push the drone up, instead of pulling from on top. This build moves the electronics from an IronQuad / BetaFPV drone onto a printed frame in that layout, with the FPV camera in a printed mount.

## 3D files

**[Open the CAD model on Toybox](https://www.make.toys/custom-toy-view/?toyId=h4yNPiaDDcSCpHPNC)** (listed there as *Cam WrapNGuard 1.5mm Frame TPU*)

The model is hosted on Toybox and there is no STL in this repo yet. See [cad/](cad/).

## Parts

| Part | Qty | Notes |
| --- | --- | --- |
| Printed frame and camera mount | 1 | TPU per the Toybox title |
| Brushless motors, 1102 18000KV | 4 | From the donor drone |
| Propellers | 4 | Mounted below the motors |
| Flight controller board | 1 | From the donor drone |
| FPV camera | 1 | From the donor drone |
| Motor and mounting screws | | Reuse the donor's; check length before tightening |

The donor is an IronQuad / BetaFPV drone. You also need a battery that matches its power connector and voltage, plus its radio transmitter and FPV goggles.

## Assembly

1. Print the parts and clear any stringing from the screw holes.
2. Take the electronics off the donor drone. Photograph the motor wiring first so each motor goes back to the same position.
3. Screw the motors to the arms. Make sure no screw reaches the motor windings.
4. Mount the flight controller in the center of the frame, keeping its original forward direction.
5. Seat the camera in the printed mount.
6. Plug in the motors and keep the wires clear of the props.
7. Leave the props off until the setup below passes.

## Setup and first flight

With **props off**, connect to [Betaflight Configurator](https://github.com/betaflight/betaflight-configurator) (if the donor's board runs Betaflight):

- Check that the model on screen tilts the same way the drone does.
- Spin each motor and confirm its position and direction.
- Fit pusher props so that every one blows air **upward, toward the motor and frame**, which pushes the drone up. If one pushes the wrong way, the prop is on upside down or that motor spins the wrong way.

Then make a short, low hover in a clear space before flying normally.

## More photos

[Full photo of the finished build](images/drone-full.jpg)

## License

[MIT](LICENSE)
