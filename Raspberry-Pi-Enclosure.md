A materials list and STL files are provided here for 3D printing and assembling an enclosure for ShootPoints-Web running on a Raspberry Pi 3 Model A+.

![Raspberry Pi enclosure mounted on a tripod](https://github.com/Lugal-PCZ/ShootPoints-Web/assets/12862907/2b77f790-6438-4181-afdd-386d7b04dd9c)

# Materials
* [Raspberry Pi 3 Model A+](https://www.raspberrypi.com/products/raspberry-pi-3-model-a-plus/)
* [Panel-mount USB type A extension cable](https://www.amazon.com/gp/product/B07C87FYLY)
* [Panel-mount micro-USB extension cable](https://www.amazon.com/gp/product/B07BK4WZV9)
* [Threaded inserts, Brass, M3 × 0.5mm](https://www.mcmaster.com/94459A130/)
* [Screws, M3 × 0.5mm Thread, 10mm Long](https://www.mcmaster.com/91698A306/)
* [14 × 14 × 7mm heatsink](https://www.amazon.com/gp/product/B0CFKHNTDV)
* [5mm magnets](https://www.amazon.com/gp/product/B09SLJ1TPT)
* (_optional_) White LED
* (_optional_) 100Ω resistor


# STL Files and 3D Printing Settings
Download the STL files from [Thingiverse](https://www.thingiverse.com/thing:6678087).

Recommended print settings are 3 layer thick walls and 15% cubic infill, with either PLA or PETG. PLA tends to warp in the hot sun, so you may need to tape the two halves together, so for that reason PETG is recommended. Supports are recommended around the power and data ports of the enclosure base, as well as under the hook if it’s printed flat.

# Assembly
1. Attach the USB cables to the enclosure bottom with the screws provided.
2. Press the magnets into their pockets on the corners of the case bottom and top, making sure that the polarity is correct to hold the pieces together. If necessary, secure the magnets with a drop of super glue.
3. With a hot soldering iron, press the brass inserts into the holes on the underside of the enclosure bottom.
4. Attach the hook to the case bottom with the 10mm long M3 screws.
5. Stick a heatsink onto the Raspberry Pi’s CPU chip.
6. Set the Raspberry Pi into the case bottom with the MicroSD card to the left and the heatsink up.
7. Plug the USB cables into Raspberry Pi and route them so that it all lies flat.

![Assembled enclosure bottom](https://github.com/Lugal-PCZ/ShootPoints-Web/assets/12862907/018bc439-010f-408e-a10e-ce407d0bede5)  
*Fully-assembled enclosure bottom*

![Enclosure hook](https://github.com/Lugal-PCZ/ShootPoints-Web/assets/12862907/5434e0c3-084f-47d4-90db-8dd08aa804d1)  
*Hook attached to the enclosure bottom*

### Optional Status LED
Instead of simply trusting that the Raspberry Pi is powered on, you can install an LED through the enclosure top to show its status.
1. Solder one of the legs of the LED to the 100Ω resistor.
2. Solder the other leg of the LED and the free end of the resistor to 10cm wires.
3. Insulate the LED legs with heatshrink tubing or tape so that they don’t short circuit.
4. Fix female GPIO connectors to the free ends of the wires.
5. Connect the LED’s anode to GPIO pin 26, and its cathode to an open ground pin.
![raspberry-pi-pinout](https://github.com/Lugal-PCZ/ShootPoints-Web/assets/12862907/c07d815c-2956-40a6-b1e8-1713175548eb)
6. Drill a small hole through the enclosure top in the middle of the short empty tube on its inside face.
7. Press the LED into the tube and seal it in place with hot melt glue or similar.

### QR Code
Print out this QR code and affix it to the Raspberry Pi enclosure so that your field crew can easily connect to ShootPoints-Web and use the software.  
![QR Code](https://github.com/Lugal-PCZ/ShootPoints-Web/assets/12862907/69b25964-f6db-41de-b542-6c30638db5ce)
![QR Code](https://github.com/user-attachments/assets/b876f5f0-d17b-4918-bb52-981a34e77af4)

