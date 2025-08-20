# Aida RPC
## Overview
**Aida RPC** is a command for testing RPC interface inside StateDB. It tests the correctness of the historic data in StateDB, communication between StateDB and VM and the RPC interface itself.

It replays **RPC requests** into the **StateDB** and compares the result with response in record.

ShadowDb can be used with RPC - see [ShadowDb documentation](https://github.com/0xsoniclabs/aida/wiki/ShadowDb) for more details

As off right now, these are the supported methods from the `eth` namespace:
1. getBalance
2. getTransactionCount
3. call
4. getCode
5. getStorageAt

![RPC](https://user-images.githubusercontent.com/84449820/234000908-d1108a9f-0b61-448f-8fb8-9feb4cd13a83.png)

## Classification
* System Under Test
    * VM and Archive
* Configurable Functional Tests
    * Check results of StateDB RPC requests
* Non-Functional Tests
    * Memory-Consumption
    * Disk-Space
    * Runtime of operations
* Data set (offline)
    * Mainnet

## Requirements
You need a configured Go language environment to build the CLI application.
Please check the [Go documentation](https://go.dev)
for the details of installing the language compiler on your system.
You will also need a RPC Recording file.

## Build
To build the `aida-rpc` application, run `make aida-rpc`.

The build process downloads all the needed modules and libraries, you don't need to install these manually.
The `aida-rpc` executable application will be created in `/build` folder.

## Run
```
./build/aida-rpc --api-recording path/to/api-recording --db-src path/to/statedb/with/archive --aida-db /path/to/aida-db <blockNumFirst> <blockNumLast>
```
executes recorded requests into StateDB with block range between **blockNumFirst-blockNumLast** and compares its results with recorded responses. \
**Requests need to be in block range of given StateDB otherwise they will not be executed.**

### Options
```
GLOBAL:
    --aida-db               path to aidaDb
    --api-recording         path to file with recordings
    --shadow-db             enable shadowDb
    --continue-on-failure   does not stop the program when results do not match.
    --db-src                path to StateDB with archive
    --db-logging            add detailed logging of db
    --log                   level of the logging of the app action ("critical", "error", "warning", "notice", "info", "debug"; default: INFO)
    --log-to-file           enables logging any data mismatch into a file
    --log-file-dir          sets dir where log file is going to be saved; default: /var/opera/Aida/logs
    --vm-impl               select VM implementation
    --workers               number of worker threads that execute in parallel (default: 4)
    --trace                 enable tracing
    --trace-debug           enable debug output for tracing
    --trace-file            set storage trace's output directory
```

