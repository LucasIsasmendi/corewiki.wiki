## Introduction

Transaction pool is a core component that handles all the transactions in memory and stores them into different queue lists. 

Provides a public API to add, delete and query by transactions or queue.

Setup jobs to expire and process transactions.

Is responsible to broadcast transactions to other peers.

## Main Functionalities

* Verify transaction.
* Process transaction.
* Checks that final balance is always positive.
* Allows only one user transaction per transaction type signature, delegate and multi.

## Components

### Queues
The queues that compound the transaction pool process flow are:
* **unverified**: entry point for transactions
* **verified pending**: when transaction is multisign and pending signatures or timestamp is in future.
* **verified ready**: block creation will include these transactions.

Transactions can be added to the pool only through API (public and peer).

[[https://github.com/LucasIsasmendi/corewiki/blob/master/images/wiki/pool/transaction-pool-queues.png]]

**Note** There is an *invalid* queue that works as a filter to avoid process same invalid transaction multiple times. This queue only store transactions id and is reset by a job worker.

### Jobs
Jobs are schedule based on config parameters.
* `transactionPoolNextProcess`: runs `processPool` every transactions.pool.processInterval period, which discard or moves transactions from unverified to pending or ready queues and broadcast only the ones with the valid flag. 
* `transactionPoolNextExpiryTransactions`: runs `expireTransactions` every transactions.pool.expiryInterval period, which discard all transactions from unverified, verified pending and verified ready. Transaction time out is based on transaction type.
* `transactionPoolNextInvalidTransactionsReset`: runs `resetInvalidTransactions` every  transactions.pool.expiryInterval, which clears invalid queue.

### Methods
* **Add**:
  - addFromPublic
  - addFromPeer
  - addReady
* **Delete**:
  - delete
  - sanitizeTransactions
  - resetInvalidTransactions
  - expireTransactions
* **Query**:
  - getUsage
  - get
  - getAll
  - getReady
* **Process**:
  - processPool
  - checkBalance

**Description TBD**

## Use Cases

### Add transaction from Public

**Description TBD**

[[https://github.com/LucasIsasmendi/corewiki/blob/master/images/wiki/pool/add-transaction-from-public.png]]

### Add transaction from Peer

**Description TBD**

[[https://github.com/LucasIsasmendi/corewiki/blob/master/images/wiki/pool/add-transaction-from-peer.png]]

### Normal process

**Description TBD**

[[https://github.com/LucasIsasmendi/corewiki/blob/master/images/wiki/pool/normal-process.png]]

### Forging a Block

**Description TBD**

[[https://github.com/LucasIsasmendi/corewiki/blob/master/images/wiki/pool/forging-block.png]]

## Transaction Pool Class
 