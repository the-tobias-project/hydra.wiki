# General tasks to get to 1.0

* Encrypted communications with authentication (no authorization needed)
* Standardized message format (e.g. BSON).  Note that the format must support raw binary items, or provide an easy  method to serialize/deserialize all items.
* Standardized communication protocol (e.g. HTTPS).
* Compress most (all?) data sent over the network.
* Portability - it should be "easy" for a developer on a *nix system to set up and run
* Documentation - how to run things, an architectural overview, configuration parameters