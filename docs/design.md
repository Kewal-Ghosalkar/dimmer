# Design Notes

## Know issues
- Depending on the MOSFET used, the MOSFET never fully turns off, I still haven't found the reason for it. Dimming still works but it may not become as dim as required. A simple fix is to add a 500 Ohm (2x 1k Ohms in parallel) in series with the output. This is not recomended however because of the wasted power. However the calculated power loss for a 1.5m white strip was less than 20mW.

- There is an extra 100uF capcaitor that was accidentally left connected between the VDD and OUT port. Please disregard it.