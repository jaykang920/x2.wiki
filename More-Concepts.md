## Shared Knowledge

### Constants

Shared constants may be defined in x2 definition files. Usually x2 event type identifiers are defined as shared integer constants.

## Structural Components

### Cases

Though flows already provide separate execution units, they are still tightly coupled with their physical threading models. And it gives us little benefit when we need to re-organize the overall threading architecture. So we introduce a *case*, a more logical execution unit, in order to support flexible re-engineering of threading architecture. In this idea, a flow is considered as a stack of relevant cases which are initialized and terminated along with their flow.

### Hub Channels

In some complicated applications, a lot of flows may be attached to a single hub. When it is clear that some of the events are meaningful to only a limited set of flows, blindly distributing those events through all the attached flows is definitely not desirable. Ports may introduce hub channels to handle this case. If a posted event is assigned to a specific channel, only the flows that is explicitly subscribing to that channel would be notified with it.
