# Chapter 8: The Trouble with Distributed Systems

## Faults and Partial Failures

- Software running on a single computer is usually **deterministic**: on a good computer it is either fully functional or completely broken, with nothing in between
- In the real world a wide range of things can go wrong, and a distributed system does not get to run on an idealized system model
- When some parts of a distributed system are broken in some unpredictable way while others work fine, this is a **partial failure**
- The difficulty with partial failures is that they are **nondeterministic**

### Cloud Computing and Supercomputing

- There are several ways to build large-scale computing systems
  - **High-performance computing (HPC)**: supercomputers with thousands of CPUs used for computationally intensive tasks
  - **Cloud computing**, at the other end of the spectrum: often associated with multitenant datacenters, elastic resource allocation and metered billing
- These approaches come with very different ways of handling faults
- This book focuses on systems for implementing **internet services**:
  - Many internet services are **online**, meaning they need to be available at all times
  - Nodes are built from **commodity machines**, which cost less than specialized hardware but have higher failure rates
  - Large datacenter networks are often based on **IP and Ethernet**
  - The bigger the system, the more likely it is that one of its components is broken, so it is reasonable to assume that **something is always broken**
  - Being able to tolerate node failures is useful for operations and maintenance, e.g. rolling upgrades without downtime
  - In a geographically distributed deployment, communication most likely goes over the **internet**, which is slower and less reliable than a local network
- To make distributed systems work, we must **accept the possibility of partial failure** and build fault-tolerance mechanisms into the software: build a **reliable system from unreliable components**
- Fault handling must be part of the software design. Even a small system will run into faults over time
- It is unwise to assume faults are rare and simply hope for the best

### Building a Reliable System from Unreliable Components

- Intuitively this seems wrong, as a system is "only as strong as its weakest link", but the idea is actually very common in computing:
  - **Error-correcting codes** allow digital data to be transmitted accurately across a channel that occasionally gets some bits wrong
  - **IP** is unreliable: packets may be dropped, delayed, duplicated or reordered. **TCP** provides a more reliable transport layer on top, retransmitting missing packets and reassembling them in the right order

## Unreliable Networks

- The distributed systems in this book are **shared-nothing systems**: a bunch of machines connected by a network
- The internet uses an **asynchronous packet network**: a node can send a message to another node, but the network gives no guarantee about **when** it will arrive, or whether it will arrive at all
- If you send a request and get no response, it is impossible to tell why:
  - The request may have been lost
  - The remote node may have failed or be temporarily unresponsive
  - The response may have been lost or delayed
- The usual way of handling this is a **timeout**: after some time you give up waiting and assume the response is not going to arrive

### Network Faults in Practice

- Even though computer networks have been built for decades, they are still **unreliable**
- Even if network faults are rare, software needs to be built to handle them
- If the error handling of network faults is not defined and tested, arbitrarily bad things can happen, because the system ends up in a situation nobody anticipated
- **Handling** network faults does not necessarily mean **tolerating** them: if the network is normally fairly reliable, a valid approach may be to show an error message to users while it is having problems. Either way, you need to know how your software reacts to network problems and make sure it can **recover** from them
