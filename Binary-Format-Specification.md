## Basic Encoding

### Variable-Length Integer Encoding

The variable-length encoding of 32/64-bit integer values relies on base-128 variants (or unsigned LEB128), where each byte, except the last one, has the MSB (most significant bit) set indicating that there are further bytes to come. The lower 7 bits of each byte are used to store the two's complement representation of the number in groups of 7 bits, least significant group first.

|32-bit Integer Range|Encoded Bytes (LSG First)|
|--------------------|-------------------------|
| 0x00000000 - 0x0000007f | 0xxxxxxx |
| 0x00000080 - 0x00003fff | 1xxxxxxx 0xxxxxxx |
| 0x00004000 - 0x001fffff | 1xxxxxxx 1xxxxxxx 0xxxxxxx |
| 0x00200000 - 0x0fffffff | 1xxxxxxx 1xxxxxxx 1xxxxxxx 0xxxxxxx |
| 0x10000000 - 0xffffffff | 1xxxxxxx 1xxxxxxx 1xxxxxxx 1xxxxxxx 0000xxxx |

For signed 32/64-bit integer values, instead of a bit complicated signed LEB128, we adopt Google Protocol Buffers' ZigZag encoding, where they are encoded with unsigned LEB128 along with the following transform:

<code>
(n << 1) ^ (n >> 31)  // for 32 bits
(n << 1) ^ (n >> 63)  // for 64 bits
</code>

### Fixed-Length Integer Encoding

The fixed-length encoding of integer values follows network (big-endian) byte order.

## Binary Format

