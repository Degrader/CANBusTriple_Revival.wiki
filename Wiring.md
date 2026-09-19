## When to Enable Termination Resistors

If you're connecting the CANBus Triple to an active CAN bus, you generally don't need to enable termination — the bus is almost certainly already terminated at each end.

If you're using the CANBus Triple to **MITM (man-in-the-middle)** a bus, you **will** need to enable termination. Cutting the bus to splice in the CBT leaves only one resistor on each side of the cut, so termination resistors must be enabled on the CBT to restore proper bus termination.

### Testing for Proper Termination

You can check a physically separated bus with a multimeter by measuring resistance between the CAN High and CAN Low lines:

- **~60 ohms** → two termination resistors present (correctly terminated)
- **~120 ohms** → only one termination resistor present (needs termination added)