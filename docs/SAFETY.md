# Safety policy

This controller is designed for a desk. A small droid can still fall, hit a drink, or damage nearby equipment.

## Required default

- Stationary mode is the default.
- Alerts use verified sounds and lights. The urgent alert may also sweep the dome while the body stays planted.
- No driving, rolling, body spinning, or fall command is allowed.
- Event text is data, never a command language for the robot.
- The controller targets the configured droid identity only.
- Bluetooth work is bounded by timeouts and can be stopped with the `DISABLED` kill switch.
- When the droid cannot be reached, alerts fall back to the computer where supported.

## Owner checklist

1. Put the droid on a stable, level surface well away from every edge.
2. Move drinks, cables, pets, and fragile objects out of reach.
3. Test one alert at a time while watching the droid. The persistent alarm can move the dome through a wide arc.
4. Keep the physical droid in sight during any hardware test.
5. Stop the controller immediately if it moves unexpectedly, disconnects repeatedly, or becomes unusually hot.
6. Do not run other Bluetooth-control applications at the same time.

The current private controller does not drive or spin the body. It can sweep the dome during an urgent alarm. Third-leg extension stays disabled unless an owner explicitly marks the surface safe and the controller confirms healthy battery and stance readbacks. The public source has not yet been released, so users cannot install or verify these controls from this preview.

## Emergency stop

The installed controller supports a `DISABLED` marker in its private runtime directory. Creating it stops pending delivery and cancels in-flight work. A future public installer must expose an equally clear stop command and show its exact path during setup.

If the droid does not stop promptly, switch it off using the manufacturer's controls and stop the host service.
