Any port of x2 is required to implement all of the core concepts described below.

## Shared Knowledge

Distributed applications usually depend on certain knowledge shared among their participating peers. This kind of shared knowledge includes common data structure and communication message format.

The shared knowledge of an application, defined in definition files, are _x-piled_ (trans-piled or cross-piled) into corresponding source files to form a part of the entire application.

### Cells

A _cell_ is a predefined common data structure shared among x2 processes that serves a single application context. As a composite data record, a cell contains one or more _properties_ with finite data types. A property data type may be primitive or composite (another cell).

### Events

An _event_ is just a special kind of cell that can travel across different flows. In order for a recipient to identify the events it receives, events carry their own type identifiers unique within a single application context.

Basically being a cell, an event may contain another cells, hence another events.

## Structural Components

### Flows

A _flow_ is an independent execution context that consumes or produces events. Flows need to be attached to the hub in order to be notified with application events.

### Hubs

### Links