In an incentivized mesh network, there is an incentive to overadvertise route metrics to get more traffic, and thus profit. So a mechanism needs to be put in place to ensure that the route is "as advertised".

# Problem Statement
Routing verification is effectively the combinations of the problem of detecting a node's real metrics such as bandwidth, latency, and packet loss, along with the problem of dealing with nodes which misbehave in the routing verification protocol. 

For both determining a node's real metrics and for detecting misbehavior in the verification protocol, there are several different approaches, characterized by:
- Who makes the measurements/observations
- How to make measurements
- How to verify the measurements/observations
- How to act on the measurements/observations

## Althea's verification scheme (does it have a name lol)
### Metric detection
- Who makes the measurements/observations: The routing node
- How to make measurements: Run ping tests at random intervals
- How to verify the measurements/observations: No need
- How to act on the measurements/observations: Update routing table, change the node's accuracy metric, (integrate maybe), adjust all future routing metrics from the node, disconnect if too bad
### Verification protocol misbehavior detection
That's the beauty and simplicity, there is no need ;) (no internode communication on the verification protocol (maybe? or do we need to give feedback to the nodes when we adjust down, might have to be modified))

## Ester
### Metric detection
- Who makes the measurements/observations: Traffic initiated by other nodes, measurements conducted by edge nodes of a subsection of the network
- How to make measurements: traffic summarisation function to keep a sample of the traffic, combine from all boundary nodes and "conservation of bandwidth" to evaluate packet loss
- How to verify the measurements/observations (protect against false accusation): Nodes runs traffic summarisation function in parallel to its neighbors, verifies all traffic summarisations and compares them (the difference is the amount of packet loss)
- How to act on the measurements/observations: disconnects from node if reports are too far off
### Verification protocol misbehavior detection
- Who makes the measurements/observations: Itself
- How to make measurements: collect bandwidth reports from neighbors, including what the neighbor heard from other neighbors.
- How to verify the measurements/observations (protect against false accusation):
  * From the perspective of core: Boundary nodes send measurements to core nodes, boundary nodes also send reports to all other boundary nodes to compute a complete in-out traffic sample for the core node. To ensure that the boundary sends the same reports to the core and boundary, every boundary node sends what they received back to the core.
  * From perspective of boundary: Measure core's metrics through the collection of summaries from neighbors
the difference is the amount of packet loss
- How to act on the measurements/observations: If multiple differing signed reports are found for the same time stamp from the same node, disconnect


Index:
- Local reputation: There is no global database of reputations
- Provider reputation: Only a node's direct upstream's reputation is taken into account
- Route reputation: The reputation of all nodes along a route is penalized

# Local provider reputation
This is the simplest method and is what Althea will use initially, where a node listens to the advertisement of its neighbors and will compute an accuracy score, of advertisement/measured. This accuracy score is then multiplied by all broadcasts from that particular node. If a neighbor's accuracy score is below a set fraction, it will be dropped and not peered to anymore.

When actual routing metrics are measured, it will be used for a fixed period of time, determined as a function of the accuracy score of the neighbor, with a less accurate neighbor, the measured routing metrics will be used for a longer period of time.

However, this relies on regular measurements to remote destinations, which does not scale for bandwidth measurements, only latency, and packet loss.

# Local provider reputation with verification
Using PKI and signatures, a route "proof" system can be constructed, which only relies on local measurements, thus allowing bandwidth to be measured. For example, look at the following network, where the connection from A -> D is being verified

    A - B - C - D

C and D signs a message stating their connection quality, and when C broadcasts their routing metrics to B, it has to back it up with this "proof".
Similarly, B and C sign their connection qualities. When B advertises to the client (A in this case), it also has to provide the chain of connection quality proofs all the way to D. This ensures that a single dishonest node cannot over advertise their connection such that it is better than it's upstream, providing that the upstream is honest.

However, this only works for a single node dishonest node per path, and fails in this example:


    A = B = E1 = C = D = E2 = F = G
             \-----------/ (= is physical connections, - is topological)

Here, the bottleneck connection is between C and D, and there are 2 colluding nodes on either side. They create a tunneled peering connection and can then advertise a better route than the original route.

# Local route reputation with verification
To overcome the problem of multiple colluding nodes, the entire route must be penalized. In the example above, if F realizes that E2 is over advertising, F would reduce the max connection quality which it would sign with E2, "pushing" the bottleneck out from the colluding nodes.

This can be achieved through a signed "over advertisement" bit within the header of the packet (or if the overhead is too high, one in n packets). When the client realize that the connection quality is not as advertised, it will send packets with the bit set to 1 instead of 0. Routers along the way will sample a fraction of packets from each downstream customer and will lower the advertised connection to that downstream provider.

To prevent the client from artificially slowing down an entire path by sending unnecessary over advertisement packets, all metrics which are advertised can be verified by any router, although the verification is only expected to be performed by edge routers.

(This is under the assumption of a pay to forward model, assumptions will be different in a pay for access model)

The following metrics can be used:
- Bandwidth (upstream only): Directly measure the upstream bandwidth of the client
- Latency (RTT including server ack time): The client sends packets with a random ID, which is replicated in the ack header of the server. 
- Packet loss (upstream only): The server includes a special ack packet in 1/n packets which states the packet loss of the upstream connection.

The measurement roles are reversed for the downstream connection.

This provides much stronger security assumptions, that if the colluding nodes are not simultaneously in the entry and exit of the path, over advertisement will not occur.

# Comparison
## Local provider reputation
### Pro
- Easy to implement
- Low memory use
### Cons
- Can only be used for latency and packet loss
- Can destabilize routing from advertisement of extreme metrics
## Local provider reputation with verification
### Pro
- Prevents negative costs
- Prevents fraud of single, non-entry nodes
### Con
- High memory cost (significant extra data (routing metrics proof) along with every routing table entry)
  * although can be resolved by generating them on demand at the cost of an extra RTT of data and latency (can also be cached, for e.g. the most common exit nodes)
- Allows malicious nodes to reuse their tarnished reputation elsewhere (local reputation only)
## Local route reputation with verification
### Pro
- Prevents negative costs
- Prevents fraud of multiple colluding nodes in almost all cases
### Con
- High memory cost (same point as above)
- Verification needs to be done (although it can be similar to mining pools, where the higher the bandwidth/hash rate, the less verification needs to be done for statistical significance)