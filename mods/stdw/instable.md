# NamuhIma Technology I2027-X Instruction Set Architecture Standard Word Module Insturction Table

> All operations are **little-endian**.

| Opcode | Byte | Action |
|-|-|-|
| `ldw` | `16` | Set the part `dst` register of `regs` to the part (the part `dst` register of `regs` .. the part `dst` register of `regs` + 3) of `ram`. |
| `strw` | `17` | Set the part (the part `dst` register of `regs` .. the part `dst` register of `regs` + 3) of `ram` to the part `src` register of `regs`. |