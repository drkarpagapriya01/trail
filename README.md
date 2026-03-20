# trail
## Aim:
To interface a seven-segment display with the 8051 microcontroller and display digits 0 to 9 sequentially using an assembly language program in Keil and simulate it in Proteus.

## Apparatus Required:
• Laptop with Keil uVision software • Proteus Design Suite

Circuit Diagram Setup in Proteus:
Open Proteus and create a new project.
Add the following components from the library: o 8051 Microcontroller (AT89C51) o Seven Segment Display (Common Anode/Cathode) o Resistors (330Ω)
Connect: o Seven Segment Display to Port P2 of the microcontroller. o Power (VCC & GND) and appropriate resistors.
Save the design and proceed to programming in Keil.
Algorithm:
Load DPTR with the address of the lookup table containing seven-segment hex values.
Load R1 with 10 (loop counter for digits 0-9).
Fetch digit patterns from the lookup table and send them to P2.
Call a delay subroutine.
Increment DPTR to get the next digit pattern.
Repeat steps 3-5 until all 10 digits are displayed.
Repeat the process infinitely.
Explanation:
