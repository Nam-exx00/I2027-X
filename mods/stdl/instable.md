# NamuhIma Technology I2027-X Instruction Set Architecture Standard Long Module Insturction Table

> All operations are **little-endian**.

| Opcode | Byte | Action |
|-|-|-|
| `ldl` | `18` | Set the part `dst` register of `regs` to the part (the part `dst` register of `regs` .. the part `dst` register of `regs` + 7) of `ram`. |
| `strl` | `19` | Set the part (the part `dst` register of `regs` .. the part `dst` register of `regs` + 7) of `ram` to the part `src` register of `regs`. |