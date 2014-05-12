## Basic Encoding

### Variable-Length Integer Encoding

The variable-length encoding of 32/64-bit integer values relies on base-128 variants (unsigned LEB128), where each byte, except the last one, has the MSB (most significant bit) set indicating that there are further bytes to come. The lower 7 bits of each byte are used to store the two's complement representation of the number in groups of 7 bits, least significant group first.

|32-bit Integer Range|Encoded Bytes (LSG First)|
|--------------------|-------------------------|
| 0x00000000 - 0x0000007f | 0xxxxxxx |
| 0x00000080 - 0x00003fff | 1xxxxxxx 0xxxxxxx |
| 0x00004000 - 0x001fffff | 1xxxxxxx 1xxxxxxx 0xxxxxxx |
| 0x00200000 - 0x0fffffff | 1xxxxxxx 1xxxxxxx 1xxxxxxx 0xxxxxxx |
| 0x10000000 - 0xffffffff | 1xxxxxxx 1xxxxxxx 1xxxxxxx 1xxxxxxx 0000xxxx |

For signed 32/64-bit integer values, instead of signed LEB128, we adopt Google Protocol Buffers' more simple method (so-called ZigZag encoding), where they are encoded with unsigned LEB128 along with the following transform:

```c
(n << 1) ^ (n >> 31)  // for 32 bits
(n << 1) ^ (n >> 63)  // for 64 bits
```

### Fixed-Length Integer Encoding

The fixed-length encoding of integer values follows network (big-endian) byte order.

## Binary Format

### Encoding Built-In Types

Each built-in data types in x2 is encoded as follows.

|Primitive Data Type|Encoding|
|-------------------|--------|
|bool|1 byte (0 for false, 1 for true)|
|byte|unsigned byte|
|int8|8-bit signed integer|
|int16|Fixed 16-bit signed integer|
|int32|ZigZag encoded signed 32-bit integer|
|int64|ZigZag encoded signed 64-bit integer|
|float32|Fixed 32 bits (IEEE 754 single-precision)|
|float64|Fixed 64 bits (IEEE 754 double-precision)|
|string|32-bit integer Length in unsigned LEB128, followed by UTF-8 encoded bytes|
|datetime|Fixed 64-bit signed integer that represents the number of microseconds elapsed since Unix epoch (00:00:00.000 on 1 January 1970 UTC)|

|Composite Data Type|Encoding|
|-------------------|--------|
|list(T)|32-bit integer count in unsigned LEB128, followed by sequence of value type|
|map(K, V)|32-bit integer count in unsigned LEB128, followed by sequence of key-value pairs|

### Encoding User-Defined Types

x2 cells and events maintain their own fingerprints to keep track of which property has been set explicitly.  And the fingerprints should precede their user-defined properties to determine which property is to be encoded/decoded. An x2 fingerprint is encoded as follows.

|Field|Description|
|-----|-----------|
|Length|32-bit integer fingerprint length in bytes, unsigned LEB128 encoded|
|Bytes|Sequence of fingerprint bytes, least significant byte first|

An x2 cell is encoded as follows. Please note that a cell does not have any type identifier. In order for a cell to be transferred across processes, it should be contained in an x2 event.

|Field|Description|
|-----|-----------|
|Fingerprint|Fingerprint encoded|
|Properties|Sequence of property values which are marked in the fingerprint|

An x2 event is the only entity that can be transferred, saved, or retrieved with its type identifier, and it is encoded as follows.

|Field|Description|
|-----|-----------|
|Type Identifier|Signed 32-bit integer event type identifier, ZigZag encoded|
|Fingerprint|Fingerprint encoded|
|Properties|Sequence of property values which are marked in the fingerprint|

## Link-Specific Format

### TCP Socket Link

In TCP socket links, an x2 event is transferred as follows.

|Field|Description|
|-----|-----------|
|Length|32-bit integer length of the following in bytes, unsigned LEB128 encoded|
|Event|Event encoded|
