# Abstract
Lottery tickets have been considered as a possible pay to create micropayments, by using a probabilistic transferring a larger amount (on which transaction costs will be less significant). A scheme is detailed below which allows these tickets to be transferred and exchanged, resolving the problem with traditional probabilistic payment schemes with high variability, as well as decrease the amount of on chain transactions.

# Blockchain Lottery Micropayments
An example of a lottery implemented with smart contracts might look like this:
```
Lottery {
Number of tickets total
Owner (pubkey)
Expires on block N
}
```
The owner creates a lottery contract and deposits some money in it, and can thus create some tickets
```
Ticket {
Contract address
Ticket numbers (consecutive integers)
Payable to (pubkey)
} Signed by Owner
```
These tickets can then be used to pay for small fractions of the value of the lottery smart contract. The winning ticket number can be calculated as hash(blockhash[-100:]) (possibly open to collusion by miners) or via an on chain random oracle, modulo the number of possible tickets.

## Possible issues

However, this implementation runs into the fundamental problem of duplicate ticket numbers. How can someone who receives a payment ensure that they receive a unique (and thus valid) ticket? In the Orchid protocol, an implementation of micropayments, they use a solution where you have to create a deposit n times the value of a lottery ticket. However, this relies on malicious nodes not being able to spend to more than n nodes at a time. If n is set too small, "double spending" would be profitable, and if n is set too big, too much capital is required to participate.

# Single Spend Lottery Tickets via Witnesses Nodes

This problem can be resolved by witnesses, nodes who's job is to observe tickets and to ensure that they are not double spent. When a node wants to create a lottery ticket, it gives it to the witness and receives a signed confirmation that they saw that particular ticket. When a node wants to check if the ticket is valid, it can query the same witness and ask for a signed confirmation of the ticket.

To incentivize witnesses to act honestly, a stake is required and is burnt whenever 2 tickets with overlapping numbers are seen, and a small service fee is required.

## Optimization and Scalability of Witness Nodes

To prevent massive storage requirements (O(n) per n tickets) on the witness node, a merkel sum tree can be used, which increases the signature size to log(n) but reduces the storage requirements to log(n).

## Fraud Detection

To make fraud from witnesses more obvious, a merkel tree of all commitments is created, meaning that any inconsistency can be found by comparing a single value, even if multiple lotteries are watched by a single witness.

The above solves the problem of a malicious node paying the same ticket number to 2 different nodes, it will have to provide proof of 2 different payees from the witness, which will either burn the witness's balance if they are colluding or is not possible.

However, when the malicious node signs both a ticket to himself, which he does not publish and a ticket which he publishes to another payee, the blockchain is unaware of the witness situation. Thus, the redemption contract will check how many signatures from witness nodes it has, and the highest one will be selected.

# Transferable Lottery Tickets via Witness Nodes

This scheme is extended to allow for multi-party value transfer, with a more generalized data structure, which consists of a Ticket followed by many Transfers. Transfers can be redeemed on-chain, and the same mechanism for preventing duplicate tickets can be used here, expect it is tracked per transfer instead of per lottery.
```
Transfer {
Contract address (does not need to be stored, implied by ticket)
Ticket numbers (consecutive integers)
Payable to (pubkey)
Hash of previous transfer or ticket
} Signed by the previous "payable to" in the chain

Payment {
Root: Ticket
Transfers (list of transfers, 0 or more, hash chained together)
}
```

## Optimization and Overhead Estimation

The problem with this is that the history of a payment needs to be carried around with the payment, with each transaction increasing the size of future transactions. Because of the limitation that ticket numbers need to be continuous (for easy bookkeeping), a naive implementation where ticket numbers are allocated sequentially will cause "fragmentation" and "mixing", where to prove that a sequence of tickets is valid, there needs to be exponential or even superexponential storage and processing growth. This can be solved by allocating the ticket numbers in blocks, within which simple linear allocation can be made. For example, say a $1 ticket has 1 million numbers, and a node has to pay 2 neighbors. By a simple linear allocation, where each payment is a new, completely independent ticket, it would require n times the amount of signature verification to spend n times the micropayment size. However, with the optimisation of breaking the 1 million ticket numbers into say 1000 "blocks" (just an example need to be adjusted), and allocating each new block to a payee, and doing linear allocation within the block, consolidation of the payment can occur. For example, say A is going to pay B $1e-6 lots of times, interleaved by paying C, first A signs B ticket 0, and then signs C ticket 1000, and then B 0-1, then C 1000-1001 with each payment not increasing the size of the storage overhead, until the $1e-3 has been paid. The block size should be tuned to be relatively big, as if no further payments are required to a node, the rest of the block can continue to be used.  

Even if this optimisation is in place, O(n) cryptographic verifications are required, where n is the number of transfers a ticket has gone through. This can be resolved in one of 2 ways. If most payments are back and forth (like where bidirectional payment channels are used), an optimisation where instead of having the transfers state A pay to B, who pays to A, who pays to B ..., a sequence number can be added to a `transfer`, and a `transfer` can be used similarly to a bidirectional payment channel. Secondly, off chain swaps of "dirty" tickets (ones with a long history) for clean tickets (ones with short histories) can occur. 

To verify each payment, n hashing functions and n verification operations are required. An old Intel CPU can verify ~20k signatures per core/s, a raspberry pi can do 7k signatures/sec. n should be restricted to maybe 100 or 50, to make verification fast. (In theory, this can be outsourced to sign verification nodes if computation is too difficult). Note, the verification does not need to be done from scratch every time, which can take significant CPU on a router. If the optimization above for block-based ticket number allocation is in place, only a _single_ signature needs to be verified on the "happy path", and the full signature verification only needs to take place at the start of a new block.

~128B of storage overhead per ticket per transfer, so ~12.8kb at n=100. In theory, this will need to be stored once per payee, and then once per "block" (which should be a large enough value that 6.4k is negligible).

# Witness Sharding

To ensure accurate fraud detection, it is important that a single witness node is responsible for some part of the network, and all witness requests and verification requests are directed towards it. This can be done by sharding, where each witness's "watch" address range is allocated with an on chain smart contract and random oracle, making it difficult to selectively attack a certain portion of the network.

# Witness Decentralization

However, having a single node as the witness for a network partition has many operational issues, such as having to maintain a very high uptime and backups (any "forgetting" of things signed before means burning the stake). This can be solved by having each witness node, as described in the scheme above, be a collection of nodes, running a DBFT consensus algorithm which maintains a consensus of what things have been signed and thus the root of the commitment merkel trees.

# On-Chain Swaps for Ether

When a node wants to cash out tickets (for example), it would like to exchange some tickets for some ether. It can create a smart contract which implements "the first person to pay x ether into this contract receives a bunch of tickets with merkel root y". Then, the node can publish their tickets to other nodes which may want to trade with it, and if it wants to take the deal, it just needs to send a transaction to the smart contract, and it will receive redeeming rights to the ticket. (This requires some rework on the witness end, that they all need to be eth nodes which can verify "this smart contract exists and has some certain state")
