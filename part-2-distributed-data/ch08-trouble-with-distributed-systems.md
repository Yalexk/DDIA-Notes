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

### Detecting Faults

- Many systems need to be able to **detect faults automatically**, e.g. a load balancer should stop sending requests to a dead node
- The uncertainty about the network makes it difficult to tell whether a node is working or not
- If the machine is reachable but no process is listening on the destination port (e.g. the process crashed), the **OS** will close or refuse the TCP connection by replying with a **RST or FIN** packet
  - However, if the node crashed while it was handling your request, you have no way of knowing how much of the request was actually processed
- If you have access to the management interface of the network switches, you can query them to detect **link failures** at the hardware level (e.g. the remote machine is powered off)
  - This isn't always possible, e.g. when connecting over the internet
- Rapid feedback about a remote node being down is useful, but it can't be relied on
  - E.g. TCP may acknowledge that a packet was delivered, but the application may crash before handling it
- To be sure a request succeeded, you need a **positive response from the application** itself
- Conversely, if something goes wrong you may get an error at some level of the stack, but in general you have to assume you will get **no response at all**

### Timeouts and Unbounded Delays

- If a timeout is the only sure way of detecting a fault, how long should it be?
- **Long timeouts**: a long wait until a node is **declared dead**, and during that time users may have to wait or see error messages
- **Short timeouts**: detect faults faster, but carry a higher risk of incorrectly declaring a node dead when it was only suffering a temporary slowdown (e.g. a load spike)
- Prematurely declaring a node dead is problematic: handing its responsibilities over to other nodes puts additional load on them and on the network
  - If the system is already at capacity, this can cause a **cascading failure**
- Most systems use **asynchronous networks**, which have **unbounded delays**: they try to deliver packets as quickly as possible, but there is no upper limit on how long it may take

#### Network Congestion and Queueing

- The variability of packet delays is most often due to **queueing**
- If several nodes send packets to the same destination at once, the **network switch** must queue them and feed them into the destination link one by one (**network congestion**)
  - If the switch queue fills up, packets are dropped and need to be resent
- When a packet reaches the destination machine, if all CPU cores are busy, the incoming request is queued by the OS until the application is ready to handle it
- In virtualized environments, a running OS is often paused for tens of milliseconds while another VM uses a CPU core, and incoming data is buffered by the **virtual machine monitor** meanwhile, adding more delay
- TCP performs **flow control** (congestion avoidance / backpressure): a node limits its own sending rate to avoid overloading a network link or the receiving node
  - This means additional queueing at the **sender** before the data even enters the network
- In public clouds and multitenant datacenters, resources (network links, switches, even each machine's network interface and CPUs) are shared between customers, so network delays can be highly variable depending on how many resources a neighbour is using
- In such environments, timeouts can only be chosen **experimentally**
- Better still, systems can continually measure response times and their variability (**jitter**), and automatically adjust timeouts according to the observed response time distribution

### Synchronous Versus Asynchronous Networks

- Distributed systems would be a lot simpler if we could rely on the network to deliver packets within some fixed maximum delay, and not to drop packets
- A telephone call sets up a **circuit**: a fixed, guaranteed amount of bandwidth is reserved along the entire route for the duration of the call, so data never has to queue at any hop
  - Because there is no queueing, the maximum end-to-end latency is fixed. This is called a **bounded delay**, and this kind of network is **synchronous**

#### Can We Not Simply Make Network Delays Predictable?

- Datacenter networks and the internet use **packet switching** because they are optimised for **bursty traffic**
- TCP dynamically adapts its rate of data transfer to the available network capacity, and doesn't use any bandwidth while idle
- A circuit is good for things like phone calls, where we need to transfer a constant number of bits per second for the duration of the call
