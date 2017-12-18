## Introduction
Is a component that handles all the transactions in memory and stores them into different queue lists.

In memory pool lists are:
* **unverified**: entry point for transactions
* **verified pending**: when transaction is multisign and pending signatures or timestamp is in future.
* **verified ready**: block creation will include these transactions.

The way transactions can be added to the pool are:
* API
* Block

## Use Cases

### Add transactions from API

### Add transactions from Block

## Components

### Transaction Pool Class
 