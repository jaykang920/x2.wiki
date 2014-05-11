# Definition

## Definition Unit

The x2 definition of an application domain is x-piled by its unit, which is normally a single text file.
An x2 definition unit has the following attributes:

* namespace
** optional
** Source package path where the x-piled source file resides

## Definition Elements

An x2 definition unit may have one or more of the following elements:

|Element|Child Element|
|consts|const|
|cell|property|
|event|property|

### cell

### event

### constant

## Built-In Data Types

### Primitive Data Types

|Name|Description|
|----|-----------|
|bool|Boolean (true/false) value|
|byte|1-byte (8-bit) unsigned integer|
|int8|1-byte (8-bit) signed integer|
|int16|2-byte (16-bit) signed integer|
|int32|4-byte (32-bit) signed integer|
|int64|8-byte (64-bit) signed integer|
|float32|Single-precision (4-byte) floating point number|
|float64|Double-precision (8-byte) floating point number|
|string|UTF-8 encoded character string|
|datetime|Represents an instant in time, typically expressed as a date and time of day in UTC (Coordinated Universal Time)|

### Composite Data Types

|Name|Description|
|----|-----------|
|list(T)|An ordered list of values|
|map(K, V)|A collection of key/value pairs|