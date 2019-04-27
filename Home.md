List of things to be done to turn this code to production grade software:

* Instead of hard-coding cluster configuration read it from a configuration file. Also, use scripts to set up the infrastructure.

* Cluster configuration info should not be passed as arguments, use a Reader monad or a Reader transformer monad instead.

* Handle exceptions all through the code, log every significant event and exception, revisit networking layer - protocols, options, threshold values, retry strategy ...

* Are the data structures currently in use the best ones to use? Indexing into a list is not O(1), but arrays cannot be resized efficiently. What's the equivalent of Java's ArrayList?

* 
