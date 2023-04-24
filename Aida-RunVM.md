### Run VM

## Overview
A tool for simulating a block processing with an experimental StateDB and/or virtual machine.

![image](https://user-images.githubusercontent.com/6135904/233942473-17f4811f-1f2d-49c3-b026-0c0ac32dd8d9.png)

## Classification
* System Under Test
    * StateDB
    * Virtual Machine
* Configurable Functional Tests
    * End state: compare StateDB to the generated world-state in last block
    * Transaction: check per transaction the modified portion of world-state (ie. substate)
    * VM: check receipt of transactions
* Non-Functional Tests
    * Memory-Consumption
    * Disk-Space
    * Runtime of operations 
* Data set (offline)
    * Mainnet substate
    * Testnet substate

## Run
```
./build/aida-runvm --aida-db path/to/aida-db --db-impl <geth/carmen/memory/flat> --vm-impl <geth, lfvm> <first block> <last block>
```
This command performs block processing of the specified block range (inclusive). The initial StateDB is primed using substate from `--aida-db`. During block processing, a transaction calls a virtual machine which issues a series of StateDB operations to a selected storage system.

**Options**
```
GLOBAL OPTIONS:
   --workers value            Number of worker threads that execute in parallel (default: 4)
   --substatedir value        Data directory for substate recorder/replayer
   --archive                  set node type to archival mode. If set, the node keep all the EVM state history; otherwise the state history will be pruned. (default: false)
   --archive-variant value    set the archive implementation variant for the selected DB implementation, ignored if not running in archive mode
   --carmen-schema value      select the DB schema used by Carmen's current state DB (default: 0)
   --chainid value            ChainID for replayer (default: 250)
   --continue-on-failure      continue execute after validation failure detected (default: false)
   --cpuprofile value         enables CPU profiling
   --deletiondir value        sets the directory containing deleted accounts database
   --disable-progress         disable progress report (default: false)
   --sync-period value        defines the number of blocks per sync-period (default: 300)
   --keep-db                  if set, statedb is not deleted after run (default: false)
   --max-transactions value   limit the maximum number of processed transactions, default: unlimited (default: -1)
   --memory-breakdown         enables printing of memory usage breakdown (default: false)
   --memprofile value         enables memory allocation profiling
   --prime-seed value         set seed for randomizing priming (default: 1682326086358259440)
   --prime-threshold value    set number of accounts written to stateDB before applying pending state updates (default: 0)
   --profile                  enables profiling (default: false)
   --prime-random             randomize order of accounts in StateDB priming (default: false)
   --skip-priming             if set, DB priming should be skipped; most useful with the 'memory' DB implementation (default: false)
   --db-impl value            select state DB implementation (default: "geth")
   --db-variant value         select a state DB variant
   --db-src-dir value         sets the directory contains source state DB data
   --db-tmp-dir value         sets the temporary directory where to place state DB data; uses system default if empty
   --db-logging               enable logging of all DB operations (default: false)
   --db-shadow-impl value     select state DB implementation to shadow the prime DB implementation
   --db-shadow-variant value  select a state DB variant to shadow the prime DB implementation
   --updatedir value          set update-set database directory
   --validate-tx              enables transaction state validation (default: false)
   --validate-ws              enables end-state validation (default: false)
   --validate                 enables validation (default: false)
   --vm-impl value            select VM implementation (default: "geth")
   --aida-db value            set substate, updateset and deleted accounts directory
```