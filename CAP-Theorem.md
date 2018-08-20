# [Brewer's conjecture and the feasibility of consistent, available, partition-tolerant web services (2002)](https://dl.acm.org/citation.cfm?id=564601)

It is impossible for a web service to provide the following guarantees:
* Consistency (i.e. equivalence to having a single up-to-date copy of the data)
* Availability
* Partition-tolerance

All 3 are desired for ACID databases (e.g. billing info, commercial transaction records)
* Atomic - operations commit or fail in their entirety
* Consistent - transactions never observe or result in inconsistent data
* Isolated - uncommitted transactions are isolated from each other
* Durable - once a transaction is committed it is permanent



### Intuitive explanation
The easiest way to understand CAP is to think of two nodes on opposite sides of a partition
* AP: Allowing at least one node to update state will cause the nodes to become inconsistent, thus forfeiting C
* CP: If the choice is to preserve consistency, one side of the partition must act as if it is unavailable, thus forfeiting A
* CA: Only when nodes communicate is it possible to preserve both consistency and availability, thereby forfeiting P.

### Asynchronous models
If no clocks are available, it is impossible to provide consistent data even allowing stale data to be returned when messages are lost.

### Partially synchronous models
It is possible to achieve a practical compromise between consistency and availability. So most real-world systems settle for returning most of the data, most of the time.

# [CAP Twelve Years Later: How the "Rules" Have Changed](https://www.infoq.com/articles/cap-twelve-years-later-how-the-rules-have-changed) - Eric Brewer (2012)

### ACID vs. BASE (opposites)
* ACID properties focus on consistency and are the traditional approach of databases
* The goal of BASE is to capture the emerging design approaches for high availability and to make explicit both the choice and the spectrum
* Modern large-scale wide-area systems, including the cloud, use a mix of both approaches.

### BASE
* Basically Available
* Soft state
* Eventually consistent

# EXT (not in this last paper) 5142 first slide deck
*FLP* - A theorem that says it is impossible to guarantee "live" fault-tolerance in asynchronous systems (here, "live" ≡ certain to make progress)
*Soft state* and *eventual consistency* are techniques that work well in the presence of partitions and thus promote availability.

The cloud is "inconsistent by design" in order to overcome availability

### *aaS
*Infrastructure as a Service* - cloud vendor rents you some hardware (e.g. EC2)
*Software as a Service* - cloud vendor runs some software that you use remotely (e.g. salesforce.com)
*Platform as a Service* - cloud vendor creates a sophisticated platform (typically a software environment) and runs your custom solution elastically (e.g. Heroku)

In practical modern implementations, partitions are rare and we have almost perfect availability and consistency.

# CAP criticism: [blog](http://dbmsmusings.blogspot.com/2010/04/problems-with-cap-and-yahoos-little.html) || [paper](http://cs-www.cs.yale.edu/homes/dna/papers/abadi-pacelc.pdf)


[A Review of Experiences with Reliable Multicast](https://onlinelibrary.wiley.com/doi/pdf/10.1002/%28SICI%291097-024X%2819990725%2929%3A9%3C741%3A%3AAID-SPE259%3E3.0.CO%3B2-I)



[Werner Vogel blog](https://www.allthingsdistributed.com/)

[Trading Consistency for Availability in Distributed Systems](https://ecommons.cornell.edu/handle/1813/7235)