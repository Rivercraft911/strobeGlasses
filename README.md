# Strobe Glasses

[![CAD render of the glasses with both LCD lenses switching between dark and clear](assets/strobe-glasses.gif)](assets/strobe-glasses.jpg)

Have you been seeing too much? Disappointed by the lack of stuttering in your reality? Introducing Strobe Glasses.

Open-source strobe glasses for experimenting with visual reaction-time training.

One LCD shutter slides into each side of the printed frame. A button on the
temple adjusts how fast the lenses switch and how long they stay dark.

<a href="assets/mk1-clear.jpg"><img src="assets/mk1-clear.jpg" width="49%" alt="Assembled MK1 glasses with the workbench visible through the near lens"></a>
<a href="assets/mk1-dark.jpg"><img src="assets/mk1-dark.jpg" width="49%" alt="The same lens darkened, with its wires running along the frame to the temple board"></a>

<details>
<summary>Watch the shutters switch on the bench (2.5-second loop, flashing lenses)</summary>

![A close-up of the assembled glasses switching between clear and dark on the workbench](assets/mk1-demo.webp)

[Download the MP4](assets/mk1-demo.mp4?raw=1)

</details>

The MK1 PCB uses an ATtiny402, with USB-C charging and an output for each eye.

![Angled KiCad renders of the MK1 PCB](assets/pcb-front-back.png)

[KiCad project](strobeGlassesMK1/) · [Interactive PCB BOM](strobeGlassesMK1/bom/ibom.html) · [Electronic parts](hardware-library/BOM.md) · [Glasses STEP](mechanical/strobe-glasses-mk1.step) · [Print and assemble](mechanical/TOP_LOAD.md) · [Firmware](firmware/strobe_glasses/)

![Voltage decay across one LCD valve after disabling the 5 V PSU output](assets/lcd-5v-psu-off.png)

Electrical decay after disabling the 5 V PSU output (90–10%: 477 ms).
Shorting the valve leads clears it much faster.
