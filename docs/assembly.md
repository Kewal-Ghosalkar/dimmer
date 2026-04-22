# Assembly Guide

## Step 1: PCB and Parts
- Use the Gerber files in 'hardware/PCB/Fabrication' 
- Using generic components is possible but check 'hardware/PCB/Design' for a full parts list

## Step 2: Soldering
![Complete soldered PCB](images/soldered_pcb.jpeg)

- **Ignore** the 10uF capacitor placed between VDD and the OUT pin
- Standard THT soldering tips apply
- Ensure both ICs are oriented correctly
- Ensure both the MOSFET and BJT are oriented as shown on the silkscreen
- Ensure Diodes are oriented correctly based on the silkscreen

## Step 3: Debugging
- There is a debugging port that exposes GND, VDD and the outputs from the LDR and 555 Timer.
- THT components can be probed directly using the GND from the debugging port as a reference