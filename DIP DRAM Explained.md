#DIP DRAM Explained

The information below gives a brief description of the DRAM chip in question that DRAMutils is based on.

## Chip Layout

Before explaining how the functions in the library work it is necessary to
briefly describe the layout of the DRAM chip.

The chip in question is the Hitachi HM50256-15 which has:

* 9 Address pins
* 1 Data Out pin
* 1 Data In pin
* 1 Row Address Strobe (RAS) pin
* 1 Column Address Strobe (CAS) pin
* 1 Vcc (+5V) pin
* 1 Vss (GND) pin

The exact layout of the pins can be seen in the image below:
![DRAM pins](Project-Images/DRAM-chip-layout.png)
