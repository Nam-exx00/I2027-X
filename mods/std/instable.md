# NamuhIma Technology I2027-X Instruction Set Architecture Standard Module Insturction Table

> All operations are **little-endian**.

## Content

1. Immediate Operation
2. Register Teleport
3. Basic Operation
4. Bitwise Operation
5. Shift Operation
6. Data Compare
7. Condition Jump
8. Memory Operation

## Immediate Operation

| Opcode | Byte | Action |
|-|-|-|
| `ldi` | `00` | Set the part `dst` register of `regs` to `imm`. | 
| `adi` | `01` | Perform addition on the part `dst` register of `regs` and `imm`, and store the result in the part `dst` register of `regs`. |
| `lsi` | `02` | Perform a logical left shift on the part `dst` register of `regs` by `imm`, and store the result in the part `dst` register of `regs`. |

## Register Teleport

| Opcode | Byte | Action |
|-|-|-|
| `cpy` | `03` | Copy the part `src` register of `regs` to the part `dst` register of `regs`. |

## Basic Operation

| Opcode | Byte | Action |
|-|-|-|
| `add` | `04` | Perform addition on the part `dst` register of `regs` and the part `src` register of `regs`, and store the result in the part `dst` register of `regs`. |
| `sub` | `05` | Perform subtraction on the part `dst` register of `regs` and the part `src` register of `regs`, and store the result in the part `dst` register of `regs`. |

## Bitwise Operation

| Opcode | Byte | Action |
|-|-|-|
| `and` | `06` | Perform an AND operation on the part `dst` register of `regs` and the part `src` register of `regs`, and store the result in the part `dst` register of `regs`. |
| `or` | `07` | Perform an OR operation on the part `dst` register of `regs` and the part `src` register of `regs`, and store the result in the part `dst` register of `regs`. |
| `xor` | `08` | Perform an XOR operation on the part `dst` register of `regs` and the part `src` register of `regs`, and store the result in the part `dst` register of `regs`. |

## Shift Operation

| Opcode | Byte | Action |
|-|-|-|
| `lsf` | `09` | Perform a logical left shift on the part `dst` register of `regs` by the part `src` register of `regs`, and store the result in the part `dst` register of `regs`. |
| `rsf` | `0A` | Perform a logical right shift on the part `dst` register of `regs` by the part `src` register of `regs`, and store the result in the part `dst` register of `regs`. |
| `asf` | `0B` | Perform an arithmetic right shift on the part `dst` register of `regs` by the part `src` register of `regs`, and store the result in the part `dst` register of `regs`. |

## Data Compare

| Opcode | Byte | Action |
|-|-|-|
| `eq` | `0C` | If the part `dst` register of `regs` equals the part `src` register of `regs`, set the part `dst` register of `regs` to `1`. Else set the part `dst` register of `regs` to `0`. |
| `neq` | `0D` | If the part `dst` register of `regs` does not equal the part `src` register of `regs`, set the part `dst` register of `regs` to `1`. Else set the part `dst` register of `regs` to `0`. |
| `lt` | `0E` | If the part `dst` register of `regs` is less than the part `src` register of `regs`, set the part `dst` register of `regs` to `1`. Else set the part `dst` register of `regs` to `0`. |
| `slt` | `0F` | If the part `dst` register of signed `regs` is less than the part `src` register of signed `regs`, set the part `dst` register of `regs` to `1`. Else set the part `dst` register of `regs` to `0`. |

## Condition Jump

| Opcode | Byte | Action |
|-|-|-|
| `tre` | `10` | If the part `dst` register of `regs` is not `0`, copy the part `src` register of `regs` to the part `0` register of `regs`. |
| `fls` | `11` | If the part `dst` register of `regs` is `0`, copy the part `src` register of `regs` to the part `0` register of `regs`. |

## Memory Operation

| Opcode | Byte | Action |
|-|-|-|
| `ld` | `12` | Set the part `dst` register of `regs` to the part (the part `dst` register of `regs`) of `ram`. |
| `lds` | `13` | Set the part `dst` register of `regs` to the part (the part `dst` register of `regs` .. the part `dst` register of `regs` + 1) of `ram`. |
| `str` | `14` | Set the part (the part `dst` register of `regs`) of `ram` to the part `src` register of `regs`. |
| `strs` | `15` | Set the part (the part `dst` register of `regs` .. the part `dst` register of `regs` + 1) of `ram` to the part `src` register of `regs`. |