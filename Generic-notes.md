## [The PageRank Citation Ranking: Bringing Order to the Web (pdf)](http://ilpubs.stanford.edu:8090/422/1/1999-66.pdf)

An approximation of the overall relative importance of web pages. 

A page has a high rank if the sum of the ranks of its backlinks (page A is a *backlink* of B iff A has a link to B) is high. This covers both the case when a page has many backlinks and when a page has a few highly ranked backlinks.

The average web page quality experienced by a user is higher than the quality of the average web page. This is because the simplicity of creating and publishing web pages results in a large fraction of low quality web pages that users are unlikely
to read.

## Derecho

Library for coordinating distributed actions.
* structures apps into patterns of subgroups and shards
* supports state machine replication within shards
* provides mechanisms that assist in restart after failures

## [Dremel: Interactive Analysis of Web-Scale Datasets (pdf)](https://storage.googleapis.com/pub-tools-public-publication-data/pdf/36632.pdf)

*in situ* - ability to access data 'in place', e.g., in a distrubted file system (e.g., GFS) or another storage layer (e.g., Bigtable)

### MapReduce and Dremel

## [Hogwild!: A Lock-Free Approach to Parallelizing Stochastic Gradient Descent (pdf)](https://arxiv.org/pdf/1106.5730.pdf)

## Memcached
* Separate cache and persistent storage systems (allows for independent scaling) (in memory)
* importance of monitoring/debugging vs performance
* stateful components are more operationally complex than stateless
* prioritize gradual rollout of new features even if it means temporary heterogeneity
* simplicity

## data science survey (??)
* 3.2. Data Initiatives by Governments
* data science = statistics + informatics + computing + communication + sociology + management | data + environment + thinking
* 7.1. Data Scientists in a Sexy Profession

## raft
* equivalent to multi-paxos (series of decisions a la log)
* randomized election timeout
* heartbeat timeout
* easier to understand than paxos

## paxos
* it's complicated (maybe) because it derives from the single decision base case

*virtual synchrony* - Each message is delivered to all the group members, in the identical order, and this is true even when two messages are transmitted simultaneously by different senders

## pbcast
* A pbcast message can be visualized as a sort of frontier advancing through the network over a spanning tree. 
* Each process first learns of the pbcast either during the initial multicast, or in rounds of gossip that occur over low-latency links between processes and their neighbors

## pbcast rounds (run concurrently)
* Optimistic dissemination protocol - use unreliable multicast primitive (e.g., IP multicast)
* 2-phase anti-entropy protocol
  * randomly choose other members
  * send a summary of message histories to chosen members
  * solicit copies of messages they discover they are lacking
  * in order to: converge toward identical histories

*anti-entropy* - protocols that detect and correct inconsistencies in a system by continuous gossiping

*hard failures* - crash failures or network partitionings

*soft failures* - failure to receive a message that was correctly delivered (probably because of buffer overflow)

## pbcast vs other gossip protocols
* emphasize common suffix of msg histories (rather than prefix)
  * when a msg is old enough, the protocol gives up and marks it as lost
  * avoid unable to catch up due to transient failures
  * avoid filling buffers

## pbcast optimizations
1. soft-failure detection
2. round retransmission limit
3. cyclic retransmissions
4. most-recent-first retransmission
5. independent numbering of rounds
6. random graphs for scalability
7. multicast for some retransmissions

## pbcast to process group satisfies:
* *atomicity* - all or nothing (practically: almost all or almost none)
* *throughput stability* - variation in throughput is low in comparison to typical multicast rates
* *ordering* - messages are ordering in FIFO on per-sender basis. Allows for stronger orderings to be layered over (e.g., total ordering)
* *multicast stability* - detect stability of messages. stable messages can be safely GC'd
* *detection of lost messages* - processes that did not receive a message are informed (upcall)
* *scalability* - costs are constant or grow slowing with network size. throughput variation grows slowly as well

## Hogwild!
* SGD is inherently sequential
* SGD without locking
* optimization problem is sparse (modify small parts of the decision variable) -> nearly optimal rate of convergence
* near-linear speedup in number of processors
* assume componentwise addition is atomic (compare-and-swap)
* discovered accidentally

