### Basic requirements
- The node must not block in any way. That is, it must not happen that the node is stuck endlessly waiting on any
  operation, regardless of reasons. Typical common issues here are a slow RPC server and a slow/unstable network.
- It must be possible to shut down the node cleanly and reasonably quickly (at most few seconds).
- Restarting the node must not lose any information about previously executed actions e.g. filed requests,
  claims, challenges etc.
- The node should avoid serializing anything to non-volatile storage.

### Node architecture

[[images/raisync-node-architecture.png]]

In order to satisfy above requirements, we opted for a simple thread-based approach where we moved all software
components that could potentially block into their own threads. In particular, these are `ContractEventMonitor`
and `EventProcessor`.

`ContractEventMonitor` listens for blockchain events emitted by a given contract, decodes the events into
an internal event representation (event types in `raisync.events`) and forwards decoded events to the
`EventProcessor`. The event monitor does not query the JSON-RPC server for events directly. Rather, it
does that via an instance of `EventFetcher`. Event fetcher handles communication with the JSON-RPC server
and can block. However, even if the event fetcher for, say, L2a chain, blocks, since it is only being invoked
by the contract event monitor, which runs inside a thread, it won't block the entire node. Therefore, even
if a JSON-RPC server is very slow or the connection is otherwise unreliable, the node as a whole will remain
responsive.

With the current contract implementation, we have one contract, `RequestManager`, deployed on the source chain (L2a),
and one contract, `FillManager`, deployed on the target chain (L2b). Therefore we have two event monitors,
one for each contract, and each event monitor has its own event fetcher, as can be seen in the figure above.
Each pair `(EventFetcher, ContractEventMonitor)` works independently of the other, allowing for very different
speeds between the L2 chains.


