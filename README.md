# SOIMON's 65% Keyboard

This is a 65% custom keyboard with RGB lighting, based off of a Raspberry Pi Pico microcontroller. It fits in a 3D-printable case, and has Micro USB connectivity. It's a plateless PCB, so that the LED light shows better.

# CAD

The cad consists of 2 layers, which use screws to hold everything together. 
<img width="591" height="320" alt="image" src="https://github.com/user-attachments/assets/e4ce3b75-1084-4782-a5f4-a50f659946d0" />


# PCB
Pretty simple PCB, 65% Keyboard's PCB has got a couple of parts to it - a Raspberry Pi Pico (no wireless) and, diodes, LEDs (SK6812Mini-E), capacitors (0.1uF), and keys (pretty simple). The Diodes, Capacitors, LEDs and Pi Pico are SMD, while the Cherry MX keys are THT.
<img width="630" height="206" alt="Screenshot 2026-12-08 205544" src="https://github.com/user-attachments/assets/002a4a69-a2c5-4c96-90ba-13512fdcf00c" />
<img width="894" height="389" alt="Screenshot 2026-12-19 102444" src="https://github.com/user-attachments/assets/1581ecdf-438c-4fc4-89c8-f2b4a3b4e1ab" />
<img width="557" height="338" alt="Screenshot 2026-12-19 102348" src="https://github.com/user-attachments/assets/6d6bb9ed-d40f-4876-beb0-e367ce3de640" />


# FIRMWARE

Pretty simple firmware too, used QMK (had prior experience). Haven't coded the function of the function keys (f1, f2, etc) when not in function mode, haven't decided what I want them to do.
<img width="566" height="388" alt="Screenshot 2026-12-10 100410" src="https://github.com/user-attachments/assets/e30124a6-6eba-4881-9c30-37a8c88d1df0" />

# HOW TO ASSEMBLE
Using a Micro-USD cable, plug into the Raspberry Pi Pico and upload the .uf2 firmware.
Once you've got both sides of the case printed and the firmware on, screw the PCB into the bottom section of the case with 4 M3 screws, making sure they don't protrude from the bottom. Then, attach the top section of the case with 4 M3 screws, into the screw holes in the bottom case of the PCB. Lastly, add keycaps and use it!

