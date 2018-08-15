Notes on chapter 18 taken from [Distributed Systems: Concepts and Design. 5th Edition](http://www.gecg.in/papers/ds5thedn.pdf). 
### Contents

<!-- toc -->

- [Benefits of replication](#benefits-of-replication)
  * [Performance enhancement](#performance-enhancement)
  * [Increased availability](#increased-availability)
  * [Fault tolerance](#fault-tolerance)
- [Replication transparency](#replication-transparency)
- [Replicated data consistency](#replicated-data-consistency)
- [Logical object](#logical-object)
- [Replica manager](#replica-manager)
- [Applying a single operation to a collection of replicated objects](#applying-a-single-operation-to-a-collection-of-replicated-objects)
  * [Request](#request)
  * [Coordination](#coordination)
  * [Execution](#execution)
  * [Agreement](#agreement)
  * [Response](#response)
- [Fault-tolerance](#fault-tolerance)
  * [Correctness criteria of linearizability and sequential consistency](#correctness-criteria-of-linearizability-and-sequential-consistency)
  * [Passive (primary-backup) replication](#passive-primary-backup-replication)
  * [Active replication](#active-replication)
- [Case studies](#case-studies)

<!-- tocstop -->

## Benefits of replication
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

In general, we have these five phases in the performance of a single request on replicas

### Request
* either : the front-end communicates with a single replica manager, which then communicates with other replica managers
* or : the front-end multicasts the request to the replica managers

### Coordination
All types of ordering defined for multicast also apply to requrest handling i.e.
* FIFO ordering - Most applications require this
* Causal ordering
* Total ordering

### Execution


### Agreement
e.g. in a transactional system, the replica managers may collectively agree to abort or commit the transation at this stage

### Response
One or more managers reponds to the front-end

## Fault-tolerance
### Correctness criteria of linearizability and sequential consistency

###  Passive (primary-backup) replication
Clients communicate with a distinguished replica

### Active replication
Clients communicate by multicast with all replicas

## Case studies