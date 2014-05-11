version 0.2

# Definition

## Definition Unit

The x2 definition of an application domain is x-piled by its unit, which is normally a single text file.
An x2 definition unit has the following attributes.

### namespace

Specifies the source package path where the x-piled source file resides. If this optional attribute is omitted, then the resultant source file would belong to the global (unnamed or default) package of the target language.

## Definition Elements

An x2 definition unit may have one or more of the following elements.

### consts

Defines a set of shared constant name/value pairs.

|Attribute|Description|
|---------|-----------|
|name (required)|Name of the constant set|
|type (optional)|Type of the child constants|

The value of the **type** attribute of a **consts** element is limited to the built-in primitive data types.
A **consts** element may contain one or more of the following child elements.

* const

Defines a constant value.

|Attribute|Description|
|---------|-----------|
|name (required)|Name of the constant|

### cell

Defines an x2 cell.

|Attribute|Description|
|---------|-----------|
|name (required)|Name of the cell|



### event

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