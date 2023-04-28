# Overview
Aida-substate is a tools for simulate a blockchain virtual machine using substate -- a smallest fragment of world state to execute/validate a transaction. It offers an off-the-chain execution environment which allows execution of transactions in isolation.
![image](https://user-images.githubusercontent.com/6135904/235141883-10ec1587-e2ab-4db9-837c-d10309384855.png)

## Tool classification:
* System Under Test
  * Virtual Machine
* Functional Tests
  * Detect VM errors
  * Compare transaction receipt against recorded result
* Non-functional Tests
  * Performance
* Data set (offline)
  * Mainnet
  * Testnet

## Substate Replay
```
aida-substate replay --aida-db /path/to/aida_db  --vm-impl <geth, lfvm> <first block> <last block>
```


## Tools

The substate tools use a variety of commands to replay and profile transactions. 

 - replay                executes full state transitions and checks output consistency
 - gen-deleted-accounts  executes full state transitions and records suicided accounts
 - storage-size          returns the change in storage size by transactions in the specified block range
 - code                  write all contracts into a database
 - code-size             reports code size and nonce of smart contracts in the specified block range
 - dump                  returns content in substates in json format
 - address-stats         computes usage statistics of addresses
 - key-stats             computes usage statistics of accessed storage keys
 - location-stats        computes usage statistics of accessed storage locations