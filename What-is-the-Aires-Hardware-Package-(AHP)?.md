The Aires Hardware Package (AHP) is a 32-bit central processing unit and its associated peripheral devices. The AHP is designed to be **flexible** and **transparent**.


### System Requirements

The following are the requirements that the AHP must follow:

1) The AHP shall contain a 32-bit central processing unit (CPU) herein referred to as the Aires Hardware Computer (AHC). The AHP shall be flexible and transparent in its operation to further the educational goals of the Project.

2) The AHC shall be little endian.

3) The AHC shall support a variable clock speed ranging from a human timescale to a useful timescale. This range shall include the range 0.1 - 10,000.

4) The AHC will have 16 registers categorized as follows:
 * 12 32-bit general purpose registers (A, B, C, D, E, F, G, H, I, J, K, L)
 * 1 32-bit program counter (PC)
 * 1 32-bit stack pointer (SP)
 * 1 32-bit base pointer (BP)
 * 1 8-bit flag register (FL)

5) The AHC shall have 7 1-bit flags. These flags shall be set by the following rules:

* The Zero Flag (ZF) shall be set to one if the previous arithmetic operation resulted in a zero. Otherwise, ZF shall be set to zero.
* The Carry Flag (CF) shall be set to one if the previous arithmetic operation resulted in a carry bit of one. Otherwise, CF shall be set to zero.
* The Parity Flag (PF) shall be set to one if the result of the previous arithmetic operation contains an even number of ones. Otherwise, PF shall be set to zero.
* The Sign Flag (SF) shall be set to one if the result of the previous arithmetic operation has the most significant bit set to one. Otherwise, SF shall be set to zero.
* The Overflow Flag (OF) shall be set to one if the result of the previous arithmetic operation resulted in an arithmetic overflow. Otherwise, OF shall be set to zero.
* The Interrupt Flag (IF) shall be set to one if an interrupt is triggered. Otherwise, IF shall be set to zero.
* The Trap Flag (TF) shall be set to one if an invalid CPU state is encountered. Otherwise, TF shall be set to zero.

6) The AHC shall support 32-bit floating point numbers as defined in IEE754.

7) The AHC shall maintain 4-bit memory alignment.

*Requirements may be referred to by appending the requirement number to the relevant component. Ex: AHC4, AHE17, or APL28.*
