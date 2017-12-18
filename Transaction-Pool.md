## Introduction
Is a component that handles all the transactions in memory and stores them into different queue lists.

In memory pool lists are:
* **unverified**: entry point for transactions
* **verified pending**: when transaction is multisign and pending signatures or timestamp is in future.
* **verified ready**: block creation will include these transactions.

Transactions can be added to the pool only through API (public and private).

[[https://github.com/LucasIsasmendi/corewiki/blob/master/images/wiki/pool/transaction-pool-queues.jpg]]

## Use Cases

### Add transactions from API

### Add transactions from Block

## Components

### Transaction Pool Class
 