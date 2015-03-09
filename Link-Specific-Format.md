## TCP Socket Link

In TCP socket links, an x2 event is transferred as follows.

|Field|Description|
|-----|-----------|
|Header|32-bit unsigned integer header, unsigned LEB128 encoded|
|Event|Event encoded, except the preceding length|

### Header Integer format

|Bits|Description|
|----|-----------|
|bit31~bit1|Payload length in bytes: positive 32-bit integer left-shifted by 1 bit|
|bit0 (LSB)|Boolean flag indicating whether the payload has been transformed or not|

<code>
header = (length << 1) | (transformed ? 1: 0)
</code>