# [Consistency in Non-Transactional Distributed Storage Systems (2016)](https://dl.acm.org/citation.cfm?id=2926965)

Overview of more than 50 different consistency notions, ranging from linearizability to eventual and weak consistency. Defines previous definitions especially where ambiguous.

*consistency* - providing the illusion of sequential access

### Availability > Consistency ?
In recent years, the rise of commercial Internet-scale wide-area computing caused system designers to prefer availability over consistency.

As a result, we developed 
* weak consistency
* eventual consistency
* Particular programming languages to deal with consistency
* Particular data objects
* Particular data flows

### Hierarchy of non-transactional consistency models
![Hierarchy of non-transactional consistency models](https://github.com/joshshep/cs499/blob/master/hierarchy_of_nontransactional_consistency_models.png)

*Eventual consistency* - replicas converge toward identical copies in the absence of further updates
### Eventual consistency properties
* *Eventual delivery* - if some correct replica appleis a write operation *op*, *op* is eventually applied by all correct replicas
* *Convergence* - all correct replicas that have applied the same write operations eventually reach an equivalent state
* *Termination* - all operations complete

*Strong convergence* - all correct replicas that have applied the same write operations *have* an equivalent state

### Strong eventual consistency
A storage system that enforces both eventual consistency and strong convergence

