Stateline is a framework for distributed [Markov Chain Monte Carlo](http://en.wikipedia.org/wiki/Markov_chain_Monte_Carlo) (MCMC) sampling over a cluster of machines. It uses [parallel tempering](http://en.wikipedia.org/wiki/Parallel_tempering) to run a large number of chains in parallel, taking advantage of the cluster to evaluate computationally intensive likelihood functions. Stateline uses the  library to provide fault-tolerant network communication.

Stateline comes with a headless server that can connect with workers using [ZeroMQ](http://zeromq.org/). The communications protocol is simple enough that the workers can be written from scratch in any language that supports ZeroMQ.

***

To get started with Stateline, please read the [[Installation Guide]]. The latest documentation is available here:

* [Stateline 0.1 User Manual]()
* [Stateline 0.1 C++ API Reference]()
* [Stateline 0.1 Python API Reference]()
