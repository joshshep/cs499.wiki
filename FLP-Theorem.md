# [Impossibility of distributed consensus with one faulty process](https://dl.acm.org/citation.cfm?id=214121)

The FLP theorem states that in an asynchronous network where messages may be delayed but not lost, there is no consensus algorithm that is guaranteed to terminate in every execution for all starting conditions, if at least one node may fail-stop.

Solutions exist for the synchronous case, the "Byzantine Generals" problem.

*Byzantine failure* - a component such as a server can inconsistently appear both failed and functioning to failure-detection systems, presenting different symptoms to different observers. 