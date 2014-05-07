Any port of x2 is required to implement most of the core concepts described below.

## Shared Knowledge

Distributed applications usually depend on certain knowledge shared among their participating peers. This kind of shared knowledge includes common data structure and communication message format.

### Cells

A _cell_ is a predefined common data structure shared among x2 processes that serves a single application context. 

### Events

An _event_ is just a special kind of cell that can travel across different flows. In order for a recipient to identify the events it receives, events carry their own type identifiers unique within a single application context.

Basically being a cell, an event may contain another cells, hence another events.

## Structural Components

### Flows

### Hubs

### Links