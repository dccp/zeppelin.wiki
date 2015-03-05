# Protocol specification
This file should act as specification to the Solidity contracts in the repository.

## Client worker contract (WorkAgreement)
The contract is stored in Ethereum and is an agreement between client and worker. Workers are included right from the start of the contract. The contract is valid for a certain time period. At the end of the contract the performance of the worker is reported to the main contract.

- Time period (for how long the contract is valid). This is specified in the `end` variable, which is the block number in which the contract ends.
- Redundancy (how many workers?), NIY
- Payment (where’s my money, bitch?), NIY (`price`). This is specified as the price in wei per block.
- Type of application, NIY
- Worker pubkey, `worker`
- Testers’ pubkeys, `testers`

A *contract* is purchased by a *client* from the system.

## Main contract (WorkerDispatcher)
- List of workers and their data, `workers`
- Worker -> Register Worker (worker data)
- Client -> Request work contract (requirements) -> info to create contract

Worker struct contains
- Price for a specific time interval. Suggested interval is price per blocktime.
- Max length - maximum amount of time worker is willing to work for specified price, given as number of blocks
- Type of application, NIY
- Uptime, NIY
- Pubkey

`buyContract(redundancy, length)`
This function must be called with an appropriate amount of ether.
If the value of ether is too low the function will return a non valid address.
If too much ether is provided, the excess will be returned to the sender.

`registerWorker()`
Registers workers as available for work.

## Tester
A tester is a special kind of worker which makes sure other workers are behaving according to the contract they are working on. They report their results to the contract between client and worker. When a contract expires, the results are reported to the Main Contract.

When a “client worker contract” is created testers are assigned. 

A future improvement could be testers that are dynamically assigned throughout the length of the “client worker contract”.

## Main flow
Supposed flow in the application:

### Register worker
The first thing that can happen in the network is that a Worker can register. Workers can register at any time, and as soon as they are in the main contract they are waiting for work to be assigned to them.

### "Client worker contract"-initiation
A Client can then query the network, requesting work to be done. The Client supplies the info needed and payment. The network responds by creating a new "client worker contract" which includes the client, the worker and the testers. By now the Worker doesn’t know that it has been assigned anything, and the client doesn’t know the IP of the worker. The Client then sends a message to the workers pubkey over Whisper notifying about the contract and requesting the IP. The "client worker contract" is initiated.

### "Client worker contract"-running/closing
The "client worker contract" now runs it course. Testers uptime and problems to this contract. When the contract is done the results are reported back to the "main contract" and the assigned worker(s) get reputation in how well they have done.
