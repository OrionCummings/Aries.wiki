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


## ld (Load)


## ldi (Load Immediate)


## str (Store)


## call (Call)


## ret (Return)


## cmp (Compare)


## j (Jump)


## bne (Branch Not Equal)







