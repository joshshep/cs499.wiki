# Notes on chapter 18 taken from [Distributed Systems: Concepts and Design. 5th Edition](http://www.gecg.in/papers/ds5thedn.pdf). 
### Contents

<!-- toc -->

- [Motivations for replication](#motivations-for-replication)
  * [Performance enhancement](#performance-enhancement)
  * [Increased availability](#increased-availability)
  * [Fault tolerance](#fault-tolerance)
- [Replication transparency](#replication-transparency)
- [Replicated data consistency](#replicated-data-consistency)
- [Logical object](#logical-object)
- [Replica manager](#replica-manager)
- [Applying a single operation to a collection of replicated objects](#applying-a-single-operation-to-a-collection-of-replicated-objects)
- [Fault-tolerance](#fault-tolerance)
- [Correctness criteria](#correctness-criteria)
  * [Linearizability](#linearizability)
  * [Sequential consistency](#sequential-consistency)
  * [Passive (primary-backup) replication](#passive-primary-backup-replication)
  * [Active replication](#active-replication)
- [Transactions with replicated data](#transactions-with-replicated-data)
  * [read-one/write-all](#read-onewrite-all)
  * [Available copies with validation](#available-copies-with-validation)
  * [Quorum consensus](#quorum-consensus)
  * [Virtual partition](#virtual-partition)

<!-- tocstop -->

## Motivations for replication
(e.g. browser caching)
  ### Performance enhancement
  The performance enhancement is trivial with immutable data. The replication mutable data (e.g. the web) incurs overheads in the form of protocols to ensure up-to-date data.

  ### Increased availability
  (i.e. increase in proportion of time for which a service is accessible iwth reasonable response times)

  In spite of:
  * Server failures - if each server failure is independent, we asymptotically approach 100% availability for each instance we replicate
  * Network parititons and disconnected operation - (e.g. mobile users) often copy heavily used data. This is only feasible if the user can cope with stale data and can resolve conflicts

  ### Fault tolerance
  Allows for up to f of f+1 replicated servers to fail

## Replication transparency
Clients should not have to be aware that multiple physical copies of data exist.

## Replicated data consistency
Operations performed upon a collection of replicated objects produce results equivalent to the specification of correctness for those objects (corresponding to a logical object)

## Logical object
implemented by a collection of physical copies called replicas

## Replica manager
components that contain the replicas on a given computer and perform operations upon them directly (e.g. in client-server model the replica manager is a server).

Assume all actions taken are recoverable.

## Applying a single operation to a collection of replicated objects
* read-only requests - involve no updates
* update requests - requested operation to change an object (may also involve reads)
* front end - communicate by message passing with 1+ replica managers (RM proxy). Allows for replication transparency

In general, we have these five phases in the performance of a single request on replicas

  1. Request
      * either : the front-end communicates with a single replica manager, which then communicates with other replica managers
      * or : the front-end multicasts the request to the replica managers

  2. Coordination

      Replica managers agree on whether the request should be applied and conditionally, its order relative to other requests.

      All types of ordering defined for multicast also apply to requrest handling i.e.
      * FIFO ordering - Most applications require this
      * Causal ordering
      * Total ordering

  3. Execution

      This is done tentatively i.e. it can be undone

  4. Agreement

      e.g. in a transactional system, the replica managers may collectively agree to abort or commit the transation at this stage

  5. Response

      1+ managers reponds to the front-end

## Fault-tolerance

## Correctness criteria
Linearizable implies sequentially consistent. The converse is not necessarily true.
### Linearizability
  A repliacted shared object serivce is linearizable if *for any execution*, there is some interleaving of the series of operations issued by all clients that satisfies:
  * the interleaved sequence of operations meets the sepecification of a (single) correct copy of the objects
  * the order of operations in the interleaving is consistent with the real times at which the oeprations occurred in the acutal execution

### Sequential consistency
  Weaker correctness condition. Captures the requirement concerning request processing order without appealing to *real time*

  To be sequentially consistent requires
  * the interleaved sequence of operations meets the specification of a (single) correct copy of the objects
  * The order of operations in the interleaving is consistent with the program order in which each individual client executed them

  Does not require absolute time

  Think: this is similar to shuffling together serveral packs of cards so that they intermingle in such a way as to preserve the original order of each pack

###  Passive (primary-backup) replication
Clients communicate with a distinguished replica. Cannot tolerate Byzantine failures

### Active replication
Clients communicate by multicast with all replicas

## Transactions with replicated data
Replications Schemes
### read-one/write-all
  a simple replication scheme in which read operations are performed by a single replica manager and write oeprations are performed by all of them
  
  This is impractical since it cannot be carried out if managers are unavailable (because of a crash or comm. failure).

The below replication schemes work correctly when managers are divided into subgroups by network partition
### Available copies with validation
  The *Available copies* scheme is that a client's read request on a logical object may be performed by any availabe replcia manager but an update requenst must be performed by all available replica managers in the group (assuming they have a replica of the associated object)


  available copies replication is applied in each partition. Validation procedures and inconsistencies are resolved when partitions are repaired

  We can use *version vectors* to validate conflicts between pairs of write operations. Cannot resolve read-write conflicts
### Quorum consensus
  Require that operations can be carried out within only one of the partitions.
  A subgroup must have a quorum (i.e. be large enough) in order to be allowed to continue providing a service. When a paritition is repaired, managers get up-to-date via recovery procedures

### Virtual partition
  Combining the two previous methods, if a virtual parition has a quorum, it can use available copies replication.

  The available copies algorithm is less expensive for read operations.

