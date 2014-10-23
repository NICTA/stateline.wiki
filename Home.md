Stateline is a framework for distributed [Markov Chain Monte Carlo](http://en.wikipedia.org/wiki/Markov_chain_Monte_Carlo) (MCMC) sampling over a cluster of machines. It uses [parallel tempering](http://en.wikipedia.org/wiki/Parallel_tempering) to run a large number of chains in parallel, taking advantage of the cluster to evaluate computationally intensive likelihood functions. Stateline builds on top of proven technologies such as [ZeroMQ](http://zeromq.org/) to provide fault-tolerant network communication, and [LevelDB](https://github.com/google/leveldb) to provide transactional persistence. Unlike many other "black-box" MCMC sampler libraries, Stateline aims to give to the user as much control over the MCMC process as possible, and as a result, has a more complex API and less "auto-magic".

***

To get started with Stateline, please read the [[Installation Guide|Installation Guide]]. The latest documentation is available here:

* [Stateline 0.1 User Manual]()
* [Stateline 0.1 C++ API Reference]()
* [Stateline 0.1 Python API Reference]()
