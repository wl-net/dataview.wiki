# JSON RPC

Dataview supports communicating with external services via JSON-RPC


# Adding support for additional transports

The easiest way to add support for additional transports is to implement a JSON-RPC server (or extend one of Dataview's provided JSON-RPC servers) to communicate through your transport. For example if you wanted to communicate over a REST API, you could write a RPC server that defined methods such as do_get do_post etc. and have it perform the HTTP operation within your code.