
# Chip16 VM specification
## CPU
**Endianness**: Chip16 is a _little-endian_ machine.
### Registers
* 1x 16 bit program counter (`PC`)
* 1x 16 bit stack pointer (`SP`)
* 16x 16 bit general purpose registers (`R0`..`RF`)
* 1x 8 bit flag register (`FLAGS`)