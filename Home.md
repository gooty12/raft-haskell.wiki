List of things to be done to turn this code to production grade software:

* Instead of hard-coding cluster configuration read it from a configuration file. Also, use scripts to set up the infrastructure.

* Cluster configuration info should not be passed as arguments, use a Reader monad or a Reader transformer monad instead.

* Handle exceptions all through the code, log every significant event and exception, revisit networking layer - protocols, options, threshold values, retry strategy ...

* Are the data structures currently in use the best ones to use? Indexing into a list is not O(1), but arrays cannot be resized efficiently. What's the equivalent of Java's ArrayList?

* I've taken apart the algorithm, split the server's state into multiple structures in order to use fine-grained locking but that resulted in deadlocks as I'm now required to acquire multiple locks. Also, this raises the questions of correctness. Is my algorithm correct now??

* How to send AppendEntriesRPCs as soon as a new command arrives? It would be inappropriate to wait until next heartbeat timeout to send a new request?

* Add persistence layer and snapshotting to the current implementation.
