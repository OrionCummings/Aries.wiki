# Instructions

This article contains the complete Aries Instruction Set (AIS). `.aria` files contain these instructions. The Aries CPU executes these instructions.

All instructions in every valid call structure is listed here. If you find a missing one, make a pull request!

## nop (No Operation)
Performs no operation. A nop instruction will not change the CPU state.

Example(s):
| Valid Call(s) | Description |
|-|-|
| `nop` | Performs no operation |

## hlt (Halt)
Halts the CPU. All programs must end with a halt instruction.

Example(s):
| Valid Call(s) | Description |
|-|-|
| `hlt` | Halts the CPU |

## add (Add)
Adds the contents of two registers and places the result in a third register. There are no restrictions on which registers are valid arguments.

Example(s):
| Valid Call(s) | Description |
|-|-|
| `add A B C` | Adds the contents of register A to the contents of register B and places the result in register C |
| `add H L E` | Adds the contents of register H to the contents of register L and places the result in register E |
| `add A A B` | Doubles the value of register A and places the result in register B |
| `add H I H` | Increments the value of register H by the value of register I |

## addi (Add Immediate)
Adds the value of a register and a given number and places the result in a second register. 

Example(s):
| Valid Call(s) | Description |
|-|-|
| `addi 1 B` | Adds 1 to the contents of register B and place the result in register B |
| `addi 268 H` | Adds 268  to the contents of register H and place the result in register H |
| `addi 0x1ACE6 A` | Adds 0x1ACE6 (109798<sub>10</sub>) to the contents of register A and place the result in register A |
| `addi 0b1010 H` | Adds 0b1010 (10<sub>10</sub>) to the contents of register H and place the result in register H |

## ld (Load)
Loads a value from a memory address into a given register.

| Valid Call(s) | Description |
|-|-|
| `ld 255 B` | Loads the value in memory at address 255 into register B. |
| `ld 0xFF H` | Loads the value in memory at address 0xFF (255) into register H |
| `ld 0b11111111 D` | Loads the value in memory at address 0b11111111 (255) into register D. |

## ldi (Load Immediate)
Loads a value into a given register.

| Valid Call(s) | Description |
|-|-|
| `ldi 255 B` | Loads the value 255 into register B. |
| `ldi 0xFF H` | Loads the value 0xFF (255) into register H |
| `ldi 0b11111111 D` | Loads the value 0b11111111 (255) into register D. |

## st (Store)
Stores the value in a given register to a memory address.

| Valid Call(s) | Description |
|-|-|
| `st A B` | Stores the value of register A at memory address contained in register B. |
| `st C C` | Stores the value of register C at memory address contained in register C. |

## call (Call)
Calls a given subroutine by pushing the address of the instruction following this instruction to the stack and jumping to the first instruction of the subroutine. All `call` instructions must be followed (eventually) with either a `ret` instruction or a `hlt` instruction.

| Valid Call(s) | Description |
|-|-|
| `call task` | Pushes the address of the instruction following this instruction and jumps to the label `task`. |

## ret (Return)
Returns from a subroutine called with `call`.

| Valid Call(s) | Description |
|-|-|
| `ret` | Returns from a subroutine. |

## cmp (Compare)
Compares two registers and sets the flag register accordingly. This instruction is a subtraction without any side effects. There are no restrictions on which registers are valid arguments.

Given the general instruction `cmp X Y`, flags will be set as follows:
* If the value of register X and the value of register Y are equal, then the `zero` flag will be set.
* If the immediate value of X and the value of register Y are equal, then the `zero` flag will be set.
* If the value of register X and the immediate value of Y are equal, then the `zero` flag will be set.
* If the immediate value of X and the immediate value of Y are equal, then the `zero` flag will be set.
* If the value of register X is less than the value of register Y, then the `sign` flag will be set.
* If the immediate value of X is less than the value of register Y, then the `sign` flag will be set.
* If the value of register X is less than the immediate value Y, then the `sign` flag will be set.
* If the immediate value of X is less than the immediate value Y, then the `sign` flag will be set.

Example(s):
| Valid Call(s) | Description |
|-|-|
| `cmp A B` | Subtracts the contents of a register B from the contents of register A. If A contains an equal value to B, then the result will be zero and `zero` flag will be set. |
| `cmp A A` | A will always be equal to A, so the result will be zero and the `zero` flag will be set. |
| `cmp 5 A` | Subtracts the contents of register A from 5. If A contains 5, then the result will be zero and the `zero` flag will be set. |
| `cmp 2 2` | Set the `zero` flag because 2 == 2. |
| `cmp 2 6` | Set the `sign` flag because 6 > 2. |

## j (Jump)
Sets instruction execution to continue at the target address.

Example(s):
| Valid Call(s) | Description |
|-|-|
| `j 25` | Sets up program execution from address 25 |
| `j loop` | Sets up program execution from the computed address of the label `loop`. Fails if `loop` is not defined. |


## bne (Branch Not Equal)
If the zero flag is set, then jump to the given label. If the zero flag is not set, then this instruction does nothing.

| Valid Call(s) | Description |
|-|-|
| `bne func` | If the zero flag is set, jumps to label `func`. Otherwise, does nothing. |





