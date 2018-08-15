Notes on chapter 18 taken from [Distributed Systems: Concepts and Design. 5th Edition](http://www.gecg.in/papers/ds5thedn.pdf). 
### Contents

<!-- toc -->

- [Applying a single operation to a collection of replicated objects](#applying-a-single-operation-to-a-collection-of-replicated-objects)
- [Fault-tolerance](#fault-tolerance)
  * [Correctness criteria of linearizability and sequential consistency](#correctness-criteria-of-linearizability-and-sequential-consistency)
  * [Approaches](#approaches)
- [Case studies](#case-studies)

<!-- tocstop -->

## Applying a single operation to a collection of replicated objects

## Fault-tolerance
### Correctness criteria of linearizability and sequential consistency

### Approaches
* Passive (primary-backup) replication - clients communicate with a distinguished replica
* Active replication - in which clients communicate by multicast with all replicas

## Case studies