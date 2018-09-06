## September 6th, 2018
### Pre-meeting
* outline [Google Docs](https://docs.google.com/document/d/1OkHWusWIGQsHyYatAvdiFK4zLKLs5ln3ZO6JYIpTr_0/edit?usp=sharing)
* [The CAP conjecture is dead. Now what? - Ken Birman](http://thinkingaboutdistributedsystems.blogspot.com/2017/03/the-cap-conjecture-is-dead-now-what.html)

### Post
* Birman's paper on "is CAP dead?"
* book cited in DCBlock's thesis: 
  * raynal - consensus or agreement on synchronous systems

## September 5th, 2018
### Pre-meeting
* Depth of write-up? [Google Docs](https://docs.google.com/document/d/1OkHWusWIGQsHyYatAvdiFK4zLKLs5ln3ZO6JYIpTr_0/edit?usp=sharing)
* Conclude after internship (Nov 30th - Dec 14 (end finals week))
* [deterlab](http://deter-project.org/about_deterlab) (security) vs [jepsen](https://jepsen.io/) (correctness)
  * deterlab focuses
    * concurrent experiment testbed resources (create large experimental environments)
    * library of tools/interfaces/datasets for security experiments
    * perform experimental research at scale and complexity representative of real world attacks
    * simulate human behavior
  * jepsen focuses
    * failure modes
    * correctness (vs claims)
    * discover deadlocks, crashes, consistency violations, loss/corruption of records, crash-recovery issues
* [Hogwild (2011)](https://arxiv.org/pdf/1106.5730.pdf)
  * SGD without locks
* Birman's blogs on consensus
  * [The ultimate Paxos (and Atomic Multicast) protocol (2017)](http://thinkingaboutdistributedsystems.blogspot.com/2017/03/the-ultimate-paxos-and-atomic-multicast.html)
  * [We're actually all engineers](http://thinkingaboutdistributedsystems.blogspot.com/2017/01/were-actually-all-engineers.html)
* ZooKeeper
* [RIPQ - photo caching on flash Facebook](https://dl.acm.org/citation.cfm?id=2750510&CFID=993291238&CFTOKEN=88677145)
* DHT RDMA
  * [Microsoft’s FaRM](https://www.usenix.org/system/files/conference/nsdi14/nsdi14-paper-dragojevic.pdf) 
  * [HeRD](https://www.cs.cmu.edu/~akalia/doc/sigcomm14/herd_readable.pdf)
  * [FASST](https://www.usenix.org/conference/osdi16/technical-sessions/presentation/kalia)
* [Is it sensible to try to `` teach'' cloud computing? - Ken Birman](http://thinkingaboutdistributedsystems.blogspot.com/2017/03/is-it-possible-to-teach-cloud-computing.html)
* DCBlocks
* **next**
  * tocs - transactions on computing systems (spend an afternoon in 2 weeks)
  * spe - software practice and experience
  * Vogels blog
  * [Distributed parallel inference on large factor graphs (2009)](http://www.cs.cmu.edu/~ylow/paraml_uai2009.pdf)

### Post
* grid computing (crude proto cloud computing)
* inside vs outside the datacenter (pushing to the edges)
* maybe list extra consistencies
* ~10 pages
* Frederick brooks - the mythical man-month

## August 27th, 2018
### Pre-meeting
* raft 
  * [wiki](https://en.wikipedia.org/wiki/Raft_(computer_science))
  * [paper (2014)](https://ramcloud.stanford.edu/wiki/download/attachments/11370504/raft.pdf)
  * [website](https://raft.github.io/)
  * [interactive demo](http://thesecretlivesofdata.com/raft/)
  * [summary](https://github.com/joshshep/cs499/blob/master/raft_summary.pdf)
* [paxos (2001)](https://lamport.azurewebsites.net/pubs/paxos-simple.pdf)
* [A Review of Experiences With Reliable Multicast (1999)](https://pdfs.semanticscholar.org/7c45/54d064128043897ea2226021f6fda4c64251.pdf)
  * applications: stock market, brokerage systems, air traffic control systems,
  * multicast protocol styles: ip multicast, SRM, RMTP, virtual synchrony, pbcast
* [Bimodal Multicast (1999)](https://www.cs.cornell.edu/courses/cs614/2003sp/papers/BHO99.pdf)
  * Each process first learns of the pbcast either during the initial multicast, or in rounds of gossip that occur over low-latency links between processes and their neighbors
  * atomicity, throughput stability, scalability, 
* Jepsen and deterlab ([Jepsen: A framework for distributed systems verification, with fault injection](https://jepsen.io/analyses))
* **next**
  * ML
    * [Distributed Parallel Inference on Large Factor Graphs (2009)](http://www.cs.cmu.edu/~ylow/paraml_uai2009.pdf)
      * [embarrassingly parallel](https://en.wikipedia.org/wiki/Embarrassingly_parallel)
    * [Hogwild (2011)](https://arxiv.org/pdf/1106.5730.pdf)
  * finish pbcast optimizations

### Post
* dcblocks - coordination platform from scratch. extensible and managed (not unlike raft), adaptive (look for benign failures and nastier ones). needs to be cyber and physically aware
* read master's thesis on dcblocks
* find/read Birman's blog on consensus
* gravitational gossip (not necessarily now). find and skim abstract of paper
* probabilistic is an important feature going forward
* private cloud - users understanding the mapping from logical to physical could be useful
* guard predicates. users become dependent on particular assumptions made about mapping
* compare and contrast deterlab and jepsen

## August 22nd, 2018
### Pre-meeting 
* data science survey
* [Scaling Memcache at Facebook](https://www.usenix.org/system/files/conference/nsdi13/nsdi13-final170_update.pdf)
  * TCP vs UDP (writes vs reads)
* Key-value stores
  * Amazon.com 
    * Dynamo (optimized for write heavy workload)
  * LinkedIn
    * Project Voldemort (inspired by Dynamo)
  * Github, Digg, Blizzard
    * Redis
  * Twitter, Zynga 
    * memcached (simpler design)
  * Apache Cassandra
  * TAO vs memcache
    * TAO's graph data model allows for nodes to be identified by persistent identifiers
    * TAO takes responsibility for persistence
* [mcrouter](https://code.fb.com/web/introducing-mcrouter-a-memcached-protocol-router-for-scaling-memcached-deployments/) (memcached proxy)
  * To a client, mcrouter looks like a memcached server
  * To a server, mcrouter looks like a normal memcached client
* [deterlab](http://deter-project.org/about_deterlab)
* next
  * paxos
  * raft on paxos
  * ML
    * Hogwild
    * Distributed Parallel Inference on Large Factor Graphs
  * Birman
    * A Review of Experiences With Reliable Multicast
    * Bimodal Multicast
    

### Post-meeting
* RDMA
* check year of papers/posts
* how does this wrap into consistency
* who uses which consistency and why?


## August 20th, 2018
### Pre-meeting discussion points
* [Birman's CS 5412 (cloud computing) slides](http://www.cs.cornell.edu/courses/cs5412/2016sp/Syllabus.htm)
* Distributed hash tables (key-value store) ([slides](http://www.cs.cornell.edu/courses/cs5412/2016sp/slides/IV%20-%20Overlay%20Networks.pdf)) - Dynamo
  * Content Addressable Network (CAN) - Cartesian grid
  * [Chord](https://dl.acm.org/citation.cfm?id=383071) - kind of binary search along ring, finger tables
  * Dynamo (Amazon)
* Dynamo: Amazon's shopping cart (version of Chord)
  * [Vogels' blog about dynamo](https://www.allthingsdistributed.com/2007/10/amazons_dynamo.html)
  * [Dynamo: Amazon's Highly Available Key-value Store](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
* BASE vs ACID ([slides](http://www.cs.cornell.edu/courses/cs5412/2016sp/slides/IX%20-%20BASE%20versus%20ACID.pdf))
  * ACID - A model for correct behavior of databases
  * BASE -  goal is to promote rapid responses (increase concurrency; decrease rigidity)
* Google ([architecture](http://infolab.stanford.edu/~backrub/google.html)): [PageRank](http://ilpubs.stanford.edu:8090/422/1/1999-66.pdf)
* [Paxos Made Simple](https://lamport.azurewebsites.net/pubs/paxos-simple.pdf)
* [TAO: Facebook's Distributed Data Store for the Social Graph](https://www.usenix.org/system/files/conference/atc13/atc13-bronson.pdf)
* MapReduce: "Functional" computing for big datasets. Hadoop implementation
* MapReduce and [Dremel](https://storage.googleapis.com/pub-tools-public-publication-data/pdf/36632.pdf)
* [Hogwild - Parallelizing SGD](https://arxiv.org/pdf/1106.5730.pdf)
* CAP theorem vs FLP theorem
* [Derecho](http://www.cs.cornell.edu/ken/derecho.pdf)
* [Google File System](https://static.googleusercontent.com/media/research.google.com/en//archive/gfs-sosp2003.pdf)
* BigTable
* [End-to-end system design](https://dl.acm.org/citation.cfm?id=357402)
* Elasticsearch
* Gossip

### Post
* wrath on paxos
* understandable consensus
* Birman's gossip paper - have to hear from everyone, bimodal multicast
  * tocs - transactions on computing systems (spend an afternoon in 2 weeks)
  * spe - software practice and experience
  * acm csur - 
* ch 21
* bibtex(?-like) in zotero
* maybe start the write up after Amazon?
* Many interesting topics in AI
  * Hogwild is important
* MIT barbara liscob - castro, practical byzantine fault tolerance
* deterlab - malware in the wild, 4k nodes, gridstat simulated there (emulation)
  * input ns3 - generate random topologies (simulation)
* virtual synchrony
  * farming out
  * total ordering of failures
* End-to-end: app-level (middleware handles) should handle some stuff, udp has checksum
* ACM survey in data science
* bimodal multicast paper
* 1/4 - 1/3 of time on consistencies
* deterlab
* memchache?

## August 15th, 2018
### Pre-meeting discussion points
* Snapshots not working in Zotero?
* Some sites not saving .pdf's in Zotero: e.g [A review of experiences with reliable multicast (wiley)](https://onlinelibrary.wiley.com/doi/pdf/10.1002/%28SICI%291097-024X%2819990725%2929%3A9%3C741%3A%3AAID-SPE259%3E3.0.CO%3B2-I)
* Image of various consistencies
* Cons of considering CAP [CAP Twelve Years Later: How the "Rules" Have Changed](https://www.infoq.com/articles/cap-twelve-years-later-how-the-rules-have-changed) - Eric Brewer (2012)
* Why IEEE/ACM
* Trading consistency for availability - Birman

### Post-meeting TODO
* Keep track of hours
* Find Birman's slides
* Wrap up consistencies
* Skim through topics & pick-and-choose
  * Ken's blog
  * Vogels' blog
  * Ken's class


## August 10th, 2018

Exposed to cloud computing
Conferences in cloud computing
Applied conferences -- look at papers

### Monday deliverables
* Read all of ch 18 Linearization as it relates to consistency (maybe ignore 18.4 . 18.5 is good) - building blocks from 1980's explains baseline issues
* CAP theorem paper - ken birman
* Find and read Ken birman blog from Israel sabbatical
* Read "Consistency in Non-Transactional Distributed Storage Systems"
* Set up wiki --- learning/research directory
* Figure out screen share (Google Hangouts could be nice since it’s in browser)
* ACM/IEEE
* Get IEEE membership

Some bacteria in rats remove the fear of cats. Cats also can contract this bateria
"What is consensus" what are the elements of it

Modern distributed computing implementations lack strong consistency to have more throughput (see sent paper)

Eventual consistency - (release consistency), survey paper on consistency strengths

Consistency

Replication in consistency levels

Reliable multicast

Edge and fog computing
