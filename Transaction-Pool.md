## Introduction

Transaction pool is a core component that handles all the transactions in memory and stores them into different queue lists. 

Provides a public API to add, delete and query by transactions or queue.

Setup jobs to expire and process transactions.

Is responsible to broadcast transactions to other peers.

## Components

The queues that compound the transaction pool process flow are:
* **unverified**: entry point for transactions
* **verified pending**: when transaction is multisign and pending signatures or timestamp is in future.
* **verified ready**: block creation will include these transactions.

Transactions can be added to the pool only through API (public and peer).

[[https://github.com/LucasIsasmendi/corewiki/blob/master/images/wiki/pool/transaction-pool-queues.png]]

**Note** There is an *invalid* queue that works as a filter to avoid process same invalid transaction multiple times. This queue only store transactions id and is reset by a job worker.

## Functionality
* Verify transaction.
* Process transaction.
* Checks that final balance is always positive.
* Allows only one user transaction per transaction type signature, delegate and multi.

## Use Cases

### Add transactions from Public

### Add transactions from Peer

### Normal process

### Forging a Block

## Methods

### Transaction Pool Class
 