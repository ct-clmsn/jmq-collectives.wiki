# Welcome to the jmq-collectives wiki!

This library implements collective communication algorithms used in HPC technologies (ie: MPI, OpenSHMEM). The point of this
library is to provide a pure Java implementation of the algorithms using the JeroMQ library. The OpenMPI installation and Java
bindings should suffice for most people. This library is for people that don't have access to OpenMPI and would still like to
learn, utilize, or work with an SPMD programming environment. JeroMQ is implemented in 100% Java and comes with it's own set of
[caveats](https://github.com/zeromq/jeromq/wiki). It's suggested a user review the caveats on the JeroMQ wiki prior to using this
library.

## Usage Scenario

The programming model for this library looks something like the following scenario. You have a lot of data to process that has
been loaded into a linear (Java Array, Iterator, or Stream) data structure. Typically you'd like to exhaust the threads available
on your machine but, you've hit the peak of what your processor can support - note, this is a machine dedicated to your JVM program.
At this point, you'll need to "scale out" to another machine connected by network hardware. This is where SPMD comes into play. You
send a copy of the program to another machine and run both programs 'simultaneously' and the programs use SPMD collective communication
algorithms to send data to each other in an efficient manner.

## Where Hadoop and Friends Fit Into the Picture

Hadoop does a fair job of building around the SPMD model. In Hadoop the HDFS distributed file system is the 'memory' (RAM serves
as application/processor memory and block storage cache) and sophisticated caching techniques (what Spark calls 'in-memory'
processing) are utilized to minimize network communications from the distributed file system. Hadoop places a premium on being
resilient and scaling. This library implements SPMD with an emphasis on traditional scientific computing styled problems
(stencils, meshes, etc) and utilizing data structures loaded into processor memory (RAM/application memory - not disk!) and
direct machine-to-machine communications.

## Most Apparent Use Cases

* Scientific Computing (Stencils, Fluid Flows, Meshes, etc)
* Data Frame processing
* Ensemble Machine Learning training and inference
* Distributed Memory Linear Algebra (SUMMA, Cannon, k-SVD, etc)
* Distributed Sorting

## Design Considerations and Suggestions

The C++ and Rust versions of this library (and MPI/OpenSHMEM) all rely on pointers/references and lengths to manage the amount of information
that is bundled into JeroMQ Messages. Java only has a concept of Iterators and Streams and the use of those two interfaces in this library
attempts to map over the pointer and length concept.

If there is an occasion where an element or set of elements are too large to communicate by broadcast, consider using a [pipelined-tree
broadcast](https://en.wikipedia.org/wiki/Broadcast_(parallel_pattern)#Pipelined_Binary_Tree_Broadcast). Serialize the data into a stream,
read chunks off the stream and pass them into broadcast. This may not be the most efficient mechanism for handling this problem, but, it
does solve the problem and also makes sure data chunks are communicated with a sequential ordering. As for gather and scatter, because streams are
returned, a user could send non-symmetric chunks or blocks. Since gather/scatter accept variable length data, there are opportunities for
users to partition and organize elements prior to communications.