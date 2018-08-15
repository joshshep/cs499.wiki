Notes on chapter 18 taken from [Distributed Systems: Concepts and Design. 5th Edition](http://www.gecg.in/papers/ds5thedn.pdf). 
### Contents

<!-- toc -->

- [Benefits of replication](#benefits-of-replication)
  * [Performance enhancement](#performance-enhancement)
  * [Increased availability](#increased-availability)
  * [Fault tolerance](#fault-tolerance)
- [Applying a single operation to a collection of replicated objects](#applying-a-single-operation-to-a-collection-of-replicated-objects)
- [Fault-tolerance](#fault-tolerance)
  * [Correctness criteria of linearizability and sequential consistency](#correctness-criteria-of-linearizability-and-sequential-consistency)
  * [Approaches](#approaches)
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


## Applying a single operation to a collection of replicated objects


## Fault-tolerance
### Correctness criteria of linearizability and sequential consistency

### Approaches
* Passive (primary-backup) replication - clients communicate with a distinguished replica
* Active replication - in which clients communicate by multicast with all replicas

## Case studies