Lottery tickets have been considered as a possible pay to create micropayments, by using a probabilistic transferring a larger amount (on which transaction costs will be less significant).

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
Ticket numbers (one or more)
Payable to (pubkey)
} Signed by Owner
```
These tickets can then be used to pay for small fractions of the value of the lottery smart contract.

However, this implementation runs into the fundamental problem of duplicate ticket numbers. How can someone who receives a payment ensure that they receive a unique (and thus valid) ticket? In the Orchid protocol, an implementation of micropayments, they use a solution where you have to create a deposit n times the value of a lottery ticket. However, this relies on malicious nodes not being able to spend to more than n nodes at a time. If n is set too small, "double spending" would be profitable, and if n is set too big, too much capital is required to participate.

This problem can be resolved by "bounty hunting" nodes who's job is to observe tickets and to ensure that they are not double spent. When a node wants to create a lottery ticket, it gives it to the bounty hunter and receives a signed confirmation that they saw that particular ticket. When a node wants to check if the ticket is valid, it can query the same bounty hunter and ask for a signed confirmation of the ticket.

To incentivize bounty hunters from acting honestly, a stake is required and is burnt whenever 2 tickets with overlapping numbers is seen.

To prevent massive storage requirements (O(n) per n tickets) on the bounty hunter node, a merkel sum tree can be used, which increases the signature size to log(n) but reduces the storage requirements to log(n).

To make fraud from bounty hunters more obvious, a secondly commitment of a merkel tree of the merkel sum roots (jeez that's a mouthful) can be created, meaning that any inconsistency can be found by comparing a single value, even if multiple lotteries are watched by a single bounty hunter.

The above solves the problem of a malicious node paying the same ticket number to 2 different nodes, it will have to provide proof of 2 different payees from the bounty hunter, which will either burn the bounty hunter's balance if they are colluding or is not possible.

However, when the malicious node signs both a ticket to himself, which he does not publish, and a ticket which he publishes to another payee, the blockchain is unaware of the witness situation. Thus, the redemption contract will check how many signitures from bounty hunters it has, and the highest one will be selected.

This scheme can be extended to allow for multi-party value transfer, for example, A pays B and then B pays C with the money from A, without redeeming the ticket on-chain, but that still needs some thought.

TODO: how bounty hunters are allocated (sharded), what happens when bounty hunters go offline (a bounty hunter is actually many nodes, with some sort of simple consensus system), how tickets can be swapped atomically on chain (for cashing out)