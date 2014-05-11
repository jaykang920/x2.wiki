version 0.2

# Definition

## Definition Unit

The x2 definition of an application domain is x-piled by each unit, which is normally a single text file.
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
|type (optional)|Type of the child constants (int32 by default)|

The value of the **type** attribute of a **consts** element is limited to the built-in primitive data types.
A **consts** element may contain one or more of the following child elements.

* **const**

Defines a constant value.

|Attribute|Description|
|---------|-----------|
|name (required)|Name of the constant|

### cell

Defines an x2 cell.

|Attribute|Description|
|---------|-----------|
|name (required)|Name of the cell|
|extends (optional)|Parent cell which this cell inherits from|

A **cell** element may contain one or more of the following child elements.

* **property**

Defines a cell property.

|Attribute|Description|
|---------|-----------|
|name (required)|Name of the property|
|type (required)|Data type of the property|

A property element may have a specified default value.

### event

Defines an x2 event.

|Attribute|Description|
|---------|-----------|
|name (required)|Name of the cell|
|id (required)|Event type identifier that is unique within the application domain|
|extends (optional)|Parent cell which this cell inherits from|

An **event** element may contain one or more of the child elements of a **cell**.

## Built-In Data Types

A property data type may be either one of the following built-in types or another cell/event type.

### Primitive Data Types

|Name|Description|Default Value|
|----|-----------|-------------|
|bool|Boolean (true/false) value|false|
|byte|1-byte (8-bit) unsigned integer|0|
|int8|1-byte (8-bit) signed integer|0|
|int16|2-byte (16-bit) signed integer|0|
|int32|4-byte (32-bit) signed integer|0|
|int64|8-byte (64-bit) signed integer|0|
|float32|Single-precision (4-byte) floating point number|0.0|
|float64|Double-precision (8-byte) floating point number|0.0|
|string|UTF-8 encoded character string|""|
|datetime|Represents an instant in time, typically expressed as a date and time of day in UTC (Coordinated Universal Time)|undefined|

### Composite Data Types

|Name|Description|Default Value|
|----|-----------|-------------|
|list(T)|An ordered list of values|null|
|map(K, V)|A collection of key/value pairs|null|

# XML Definition Format

The XML definition format does not have a DTD schema yet.

Follows the skeletal structure of the XML definition file.

```xml
<x2 namespace="">
    <consts name="">
        <const name="">value</const>
        ...
    </consts>
    <cell name="">
        <property name="" type=""/>
        <property name="" type="">default value</property>
        ...
    </cell>
    <event name="" id="">
        <property name="" type=""/>
        <property name="" type="">default value</property>
        ...
    </event>
</x2>
```