# Instructions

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


## ldi (Load Immediate)


## str (Store)


## call (Call)


## ret (Return)


## cmp (Compare)


## j (Jump)
Sets instruction execution to continue at the target address.

Example(s):
| Valid Call(s) | Description |
|-|-|
| `j 25` | Sets up program execution from address 25 |
| `j loop` | Sets up program execution from the computed address of the label `loop`. Fails if `loop` is not defined. |


## bne (Branch Not Equal)







