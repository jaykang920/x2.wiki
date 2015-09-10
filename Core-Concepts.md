Any port of x2 is required to implement all of the core concepts described below.
In addition, ports of x2 may include [[additional common concepts|More-Concepts]] to help specific aspects of application development.

## Shared Knowledge

Distributed applications usually depend on certain knowledge shared among their participating peers. This kind of shared knowledge includes common data structure and communication message format.

The shared knowledge of an application, defined in definition files, are _x-piled_ (trans-piled or cross-piled) into corresponding source files to form a part of the entire application.

### Cells

A _cell_ is a predefined common data structure shared among x2 processes that serves a single application domain. As a composite data record, a cell contains one or more _properties_ whose data types may be either primitive or composite (another cell).

### Events

An _event_ is just a special kind of cell that can travel across different flows. In order for a remote recipient to identify the events it receives, events carry their own type identifiers unique within a single application domain.

Basically being a cell, an event may contain another cells, hence another events.

### Fingerprints

A _fingerprint_ is an ordered set of boolean values indicating whether each cell/event proprerty has been touched (explicitly assigned) or not. Precise event dispatching and efficient wire encoding of x2 relies on the fingerprints that keep track of the properties status.

## Structural Components

Structural components are used to organize an x2 application with a simple and unified design approach.

### Flows

A _flow_ is an independent execution unit that consumes or produces events. Flows need to be attached to the hub in order to be notified with application events. Each flow has its own event queue (if required) and execution context, but its implementation details are not regulated.

Please note that a flow is not necessarily a thread. Though we usually use single-threaded flows to keep things simple, some flows may run multiple threads simultaneously. Some flows do not even have its own thread so that it can be embedded into existing applications.

### Hubs

A _hub_ is an event distribution bus to which flows are attached. In most cases, an x2 process maintains only one single hub with it. Once an event is _posted_ up to a hub, every attached flow is notified with it.

While a flow usually performs precise dispatching, a hub performs blind distribution, meaning that a posted event is pushed into all the attached flows regardless of whether they subscribed for that specific event or not.

### Links

A _link_ is a special kind of flow (or case, more desirably), which provides inter-process communication across local or remote x2 processes. Normally links are divided into clients and servers according to whether they actively initiate a session or passively wait for one.

Since a link effectively isolates the communication details from the application logic, it plays the key role in building flexible distributed applications with x2.