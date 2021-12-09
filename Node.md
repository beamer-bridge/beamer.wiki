## Notes on node implementation

### Basic requirements
- The node must not block in any way. That is, it must not happen that the node is stuck endlessly waiting on any
  operation, regardless of reasons. Typical common issues here are a slow RPC server and a slow/unstable network.
- It must be possible to shut down the node cleanly and reasonably quickly (at most few seconds).
- Restarting the node must not lose any information about previously executed actions e.g. filed requests,
  claims, challenges etc.
- The node should avoid serializing anything to non-volatile storage.

### Current node architecture

[[images/raisync-node-architecture.png]]
