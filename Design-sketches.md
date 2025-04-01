## Global design sketch

The cpu has a separate program memory and IO memory and logic.
The program memory consist of 256bytes and is adressed by a 8 bit up-down counter.
The up-down counter can be loaded with a 8 bit number, that is the jump adres.
The jump adres can be preloaded to a 8 bit register and the operation "jump" loads the jump adres to the program counter.

The IO memory consist of two flipflops, FF1 and FF2, one that can hold the value of the IO ports and one that holds the result of a logic function
between an IO port and FF1. The value of FF2 can be transferred to any of the output ports.

![Overall system plan](https://github.com/TeunTheunissen/1_bit_computer/blob/master/documentatie/img20250330_11560880.jpg)

## Program memory
![Program memory](https://github.com/TeunTheunissen/1_bit_computer/blob/master/documentatie/img20250330_11570951.jpg)


## The IO ports and logic circuit
![IO ports and logic circuits](https://github.com/TeunTheunissen/1_bit_computer/blob/master/documentatie/img20250330_12103621.jpg)

