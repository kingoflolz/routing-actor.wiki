In an incentivized mesh network, there is an incentive to overadvertise route metrics to get more traffic, and thus profit. So a mechanism needs to be put in place to ensure that the route is "as advertised".

Index:
- Local reputation: There is no global database of reputations
- Provider reputation: Only a node's direct upstream's reputation is taken into account
- Route reputation: The reputation of all nodes along a route is penalised

# Local provider reputation
This is the simplest method and is what Althea will use initially, where a node listens to the advertisement of its neighbors and will apply a "correction factor" for over advertisement. The correction factor is calculated from a function such that with a small difference between advertised and measured, the correction factor is approximately linear (if they advertise 100kbps and you get 99kbps, you will believe that they have a metric of 99kbps), but increases quickly if there is a large difference (if they advertise 100kbps and you get 50kbps, you will believe that they have a metric of 20kbps). This incentivized nodes to advertise accurately as if they over advertise their connection, it will become underutilized.

However, this scheme is open to abuse, as nodes are allowed to advertise whatever metrics they want, and are able to advertise impossible metrics (such as rtt < speed of light delay)

# Local provider reputation with verification
Using PKI and signatures, a route "proof" system can be constructed. For example, look at the following network, where the connection from A -> D is being verified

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

To prevent the client from artificially slowing down an entire path by sending over advertisement packets, all metrics which are advertised can be verified by any router, although the verification is only expected to be performed by edge routers.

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
- Allows malicious nodes to reuse their tarnished reputation elsewhere (local reputation only)
- Can destabilize routing from advertisement of outrageous metrics (edges having negative cost)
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