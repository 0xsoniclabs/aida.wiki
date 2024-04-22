# Aida VM
## Overview
Aida-VM is a tool for simulating the blockchain virtual machine using substate -- a smallest fragment of world state to execute/validate a transaction. It offers an off-the-chain execution environment which allows execution of transactions in an isolation.

![image](https://user-images.githubusercontent.com/6135904/235141883-10ec1587-e2ab-4db9-837c-d10309384855.png)

## Classification:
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

## Requirements
You need a configured Go language environment to build the CLI application.
Please check the [Go documentation](https://go.dev)
for the details of installing the language compiler on your system.

TODO

## Build
To build the `aida-vm` application, run `make aida-vm`.

The build process downloads all the needed modules and libraries, you don't need to install these manually.
The `aida-vm` executable application will be created in `/build` folder.

### Run
To use Aida VM, execute the compiled binary with the command and flags for the desired operation.

```shell
./build/aida-vm [command options] [arguments...]
```

## Replay Command
Executes full state transitions and check output consistency.
```
./build/aida-vm replay --aida-db /path/to/aida_db  --vm-impl <geth, lfvm> --validate-tx <blockNumFirst> <blockNumLast>
```
The aida-vm replay command requires two arguments:
`<blockNumFirst> <blockNumLast>`

`<blockNumFirst>` and `<blockNumLast>` are the first and
last block of the inclusive range of blocks to replay transactions.

### Options
```
replay:
   --aida-db value          set substate, updateset and deleted accounts directory
   --workers value          Number of worker threads that execute in parallel (default: 4)
   --vm-impl value          select VM implementation (default: "geth")
   --validate-tx            enables validation after transaction processing (default: false)
   --chainid value          ChainID for replayer (default: 0)
   --buffer-size value      set a buffer size for profiling channel (default: 100000)
   --cpu-profile value      enables CPU profiling
   --diagnostic-port value  enable hosting of a realtime diagnostic server by providing a port (default: 0)
   --log value, -l value    Level of the logging of the app action ("critical", "error", "warning", "notice", "info", "debug"; default: INFO) (default: "info")
   --err-logging value      defines path to error-log-file where any PROCESSING error is recorded
   --db-impl value          select state DB implementation ("memory" or "off-the-chain")
   --db-logging value       sets path to file for db-logging output
   --help, -h               show help
```

## GenDeletedAccounts Command
Executes full state transitions and record suicided accounts.
```
./build/aida-vm gen-deleted-accounts --substate-db /path/to/substate_db  --deletion-db /path/to/deletion_db <blockNumFirst> <blockNumLast>
```
The aida-vm gen-deleted-accounts command requires two arguments:
`<blockNumFirst> <blockNumLast>`

`<blockNumFirst>` and `<blockNumLast>` are the first and
last block of the inclusive range of blocks to replay transactions.

### Options
```
gen-deleted-accounts:
    --chainid       ChainID for replayer (default: 250)
    --workers       number of worker threads that execute in parallel (default: 4)
    --substate-db   data directory for substate recorder/replayer
    --deletion-db   sets the directory containing deleted accounts database
    --log           level of the logging of the app action ("critical", "error", "warning", "notice", "info", "debug"; default: INFO)
```

## GetStorageUpdateSize Command
Returns changes in storage size by transactions in the specified block range.
```
./build/aida-vm storage-size --substate-db /path/to/substate_db <blockNumFirst> <blockNumLast>
```
The substate-cli storage-size command requires two arguments:
`<blockNumFirst> <blockNumLast>`

`<blockNumFirst>` and `<blockNumLast>` are the first and
last block of the inclusive range of blocks to replay transactions.

Output log format: (block, timestamp, transaction, account, storage update size, storage size in input substate, storage size in output substate)

### Options
```
storage-size:
    --chainid       ChainID for replayer (default: 250)
    --workers       number of worker threads that execute in parallel (default: 4)
    --substate-db   data directory for substate recorder/replayer
    --log           level of the logging of the app action ("critical", "error", "warning", "notice", "info", "debug"; default: INFO)
```

## GetCode Command
Write all contracts into a database.
```
./build/aida-vm code --substate-db /path/to/substate_db --db /path/to/contracts_db <blockNumFirst> <blockNumLast>
```
The aida-vm code command requires two arguments:
`<blockNumFirst> <blockNumLast>`

`<blockNumFirst>` and `<blockNumLast>` are the first and
last block of the inclusive range of blocks to replay transactions.

The contracts of the block range are written into a levelDB database.

### Options
```
code:
    --chainid       ChainID for replayer (default: 250)
    --db            path to contracts database
    --workers       number of worker threads that execute in parallel (default: 4)
    --substate-db   data directory for substate recorder/replayer
```

## GetCodeSize Command
Reports code size and nonce of smart contracts in the specified block range.
```
./build/aida-vm code-size --substate-db /path/to/substate_db <blockNumFirst> <blockNumLast>
```
The aida-vm code-size command requires two arguments:
`<blockNumFirst> <blockNumLast>`

`<blockNumFirst>` and `<blockNumLast>` are the first and
last block of the inclusive range of blocks to replay transactions.

Output log format: (block, timestamp, transaction, account, code size, nonce, transaction type)

### Options
```
code-size:
    --chainid       ChainID for replayer (default: 250)
    --workers       number of worker threads that execute in parallel (default: 4)
    --substate-db   data directory for substate recorder/replayer
```

## SubstateDump Command
Returns content in substates in json format.
```
./build/aida-vm dump --substate-db /path/to/substate_db <blockNumFirst> <blockNumLast>
```
The aida-vm dump command requires two arguments:
`<blockNumFirst> <blockNumLast>`

`<blockNumFirst>` and `<blockNumLast>` are the first and
last block of the inclusive range of blocks to replay transactions.

### Options
```
dump:
    --workers       number of worker threads that execute in parallel (default: 4)
    --substate-db   data directory for substate recorder/replayer
```

## GetAddressStats Command
Computes usage statistics of addresses.
```
./build/aida-vm address-stats --substate-db /path/to/substate_db <blockNumFirst> <blockNumLast>
```
The aida-vm address-stats command requires two arguments:
`<blockNumFirst> <blockNumLast>`

`<blockNumFirst>` and `<blockNumLast>` are the first and
last block of the inclusive range of blocks to be analysed.

Statistics on the usage of addresses are printed to the console.

### Options
```
address-stats:
    --chainid       ChainID for replayer (default: 250)
    --workers       number of worker threads that execute in parallel (default: 4)
    --substate-db   data directory for substate recorder/replayer
```

## GetKeyStats Command
Computes usage statistics of accessed storage keys.
```
./build/aida-vm key-stats --substate-db /path/to/substate_db <blockNumFirst> <blockNumLast>
```
The aida-vm key-stats command requires two arguments:
`<blockNumFirst> <blockNumLast>`

`<blockNumFirst>` and `<blockNumLast>` are the first and
last block of the inclusive range of blocks to be analysed.

Statistics on the usage of accessed storage keys are printed to the console.

### Options
```
key-stats:
    --chainid       ChainID for replayer (default: 250)
    --workers       number of worker threads that execute in parallel (default: 4)
    --substate-db   data directory for substate recorder/replayer
    --log           level of the logging of the app action ("critical", "error", "warning", "notice", "info", "debug"; default: INFO)
```

## GetLocationStats Command
Computes usage statistics of accessed storage locations.
```
./build/aida-vm location-stats --substate-db /path/to/substate_db <blockNumFirst> <blockNumLast>
```
The aida-vm key-stats command requires two arguments:
`<blockNumFirst> <blockNumLast>`

`<blockNumFirst>` and `<blockNumLast>` are the first and
last block of the inclusive range of blocks to be analysed.

Statistics on the usage of accessed storage locations are printed to the console.

### Options
```
location-stats:
    --chainid       ChainID for replayer (default: 250)
    --workers       number of worker threads that execute in parallel (default: 4)
    --substate-db   data directory for substate recorder/replayer
    --log           level of the logging of the app action ("critical", "error", "warning", "notice", "info", "debug"; default: INFO)
```