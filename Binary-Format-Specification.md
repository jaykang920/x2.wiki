## Basic Encoding

### Variable-Length Integer Encoding

The variable-length encoding of 32/64-bit integer values relies on base-128 variants (or unsigned LEB128), where each byte, except the last one, has the MSB (most significant bit) set indicating that there are further bytes to come. The lower 7 bits of each byte are used to store the two's complement representation of the number in groups of 7 bits, least significant group first.

|32-bit Integer Range|Effective Bits|Encoded Bytes (LSG First)|
|--------------------|-------------:|-------------------------|
| 0x00000000 - 0x0000007f | 7  | 0xxxxxxx |
| 0x00000080 - 0x00003fff | 14 | 1xxxxxxx 0xxxxxxx |
| 0x00004000 - 0x001fffff | 21 | 1xxxxxxx 1xxxxxxx 0xxxxxxx |
| 0x00200000 - 0x0fffffff | 28 | 1xxxxxxx 1xxxxxxx 1xxxxxxx 0xxxxxxx |
| 0x10000000 - 0xffffffff | 32 | 1xxxxxxx 1xxxxxxx 1xxxxxxx 1xxxxxxx 0000xxxx |

For signed 32/64-bit integer values, instead of signed LEB128, 

### Fixed-Length Integer Encoding

The fixed-length encoding of integer values follows network (big-endian) byte order.

## Binary Format

