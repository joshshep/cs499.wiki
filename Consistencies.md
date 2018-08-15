[Consistency in Non-Transactional Distributed Storage Systems (2016)](https://dl.acm.org/citation.cfm?id=2926965)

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

### Eventual consistency properties
* *Eventual delivery* - if some correct replica appleis a write operation *op*, *op* is eventually applied by all correct replicas
* *Convergence* - all correct replicas that have applied the same write operations eventually reach an equivalent state
* *Termination* - all operations complete

