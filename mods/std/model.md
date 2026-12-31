# NamuhIma Technology I2027-X Instruction Set Architecture Standard Module Register & Memory Model

## Content

2. Global Register
3. Memory Item
4. Memory Allocation

## Global Register

| Register | Width (Unit: Bit) | Count | Bind |
|-|-|-|-|
| `regs` | `16` | `16` | The part `0` register of `regs` binds instruction pointer (Unit: Byte). |

## Memory Item

| Item | Width (Unit: Bit) | Bind |
|-|-|-|
| `ram` | `8` | System Memory |

## Memory Allocation

Usually most of the memory space is free, except for some areas:

| Address | Bind |
|-|-|
| `0000` | Format ID (0 = unk) |