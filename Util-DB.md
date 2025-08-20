# Util Db
## Overview
Is a util tool to update, manage and generate AidaDb.

<img width="1334" alt="aida-db" src="https://github.com/Fantom-foundation/Aida/assets/40288710/659b26af-83e6-4b20-b34f-445ff5e1c886">

## AidaDb
AidaDb contains Substates, Update sets, Deleted accounts and State Hashes.

## Requirements
You need a configured Go language environment to build the CLI application.
Please check the [Go documentation](https://go.dev)
for the details of installing the language compiler on your system.

As of right now (August 20. 2025), AidaDb from block `0` to block `12997130` requires ~85Gb of free space.

## Build
To build the `util-db` application, run `make util-db`.

Easiest way to download latest AidaDb is to use `update` tool like this:
```shell
./build/util-db update db --aida-db /path/to/future/aida-db --db-tmp /path/to/tmp --chainid 146
```
Note that you need around ~86 Gb of free space for whole Db

The build process downloads all the needed modules and libraries, you don't need to install these manually.
The `util-db` executable application will be created in `/build` folder.

## Run
```
./build/util-db command [command options] [arguments...]
```

| command   | description                                                 |
|-----------|-------------------------------------------------------------|
| clone     | Used for creation of standalone subset of aida-db or patch  |
| compact   | compact target db                                           |
| metadata  | Does action with AidaDb metadata                            |
| info      | Prints information about AidaDb                             |
| merge     | Merge source databases into AidaDb                          |
| update    | Download AidaDb updates                                     |
| validate  | Validates AidaDb using md5 DbHash                           |
| generate  | Generates various data                                      |
| priming   | Performs priming of the specified database                  |

## Run Util-db update
```
./build/util-db update command [command options] [arguments...]
```

| command      | description                                                                    |
|--------------|--------------------------------------------------------------------------------|
| db           | Download AidaDb patches either creating new database or updating existing one  |                                       
| hashes       | Download and stores block and state hashes into TargetDb for given range       |

### Util-db update db
Downloads a fresh aida-db or updates existing one.
```
./build/util-db update db --chainid (which aida-db to download) --aida-db /path/to/aida-db (empty or existing) --validate --compact 
```

### Util-db update db
Downloads and stores block and state root hashes into given aida-db.
```
./build/util-db update hashes --aida-db /path/to/existing/aida-db 
```

## Run Util-db clone
```
./build/util-db clone command [command options] [arguments...]
```

| command      | description                                                                 |
|--------------|-----------------------------------------------------------------------------|
| db           | Clone db creates aida-db subset                                             |
| patch        | Create AidaDb patch                                                         |
| custom       | clone custom creates a copy of AidaDb components from specified range       |

### Util-db clone db
Creates a new standalone subset of given aida-db or patch.
```
./build/util-db clone db --aida-db /path/to/cloned/database --target-db /path/to/new/database --validate --compact <blockNumFirst><blockNumLast>
```

### Util-db clone patch
Creates a patch of given aida-db.
```
./build/util-db clone patch --aida-db /path/to/cloned/database --target-db /path/to/new/database --validate --compact <blockNumFirst><blockNumLast>
```

### Util-db clone custom
Creates a custom copy of specifict of given aida-db.
```
./build/util-db clone custom --db-components ("all", "substate", "delete", "update", "state-hash", "block-hash", "exception") --aida-db /path/to/cloned/database --target-db /path/to/new/database --validate --compact <blockNumFirst><blockNumLast>

```
## Run Util-db generate
```
./build/util-db generate command [command options] [arguments...]
```

| command           | description                                                                    |
|-------------------|--------------------------------------------------------------------------------|
| db-hash           | Generates new db-hash. Note that this will overwrite the current AidaDb hash.  |                                       
| deleted-accounts  | Executes full state transitions and record suicided accounts                   |
| ethereum-genesis  | Extracts WorldState from ethereum genesis json into first updateset            |

### Util-db generate db-hash
Generates (and saves) MD5 hash of given AidaDb used for validation.
```
./build/util-db generate db-hash --aida-db /path/to/aida/db
```

### Util-db generate deleted-accounts
Generates deleted accounts db from given AidaDb
```
./build/util-db generate deleted-accounts --aida-db /path/to/aida/db --deletion-db /path/to/new/deletion/db <blockNumFirst><blockNumLast>
```

### Util-db generate ethereum-genesis
Generates update set from given ethereum genesis JSON file.
```
./build/util-db generate deleted-accounts --update-db /path/to/new/update/db <pathToEthGenesis>
```

## Run Util-db info
```
./build/util-db info command [command options] [arguments...]
```

| command           | description                                                                      |
|-------------------|----------------------------------------------------------------------------------|
| del-acc           | Prints deletion info about an account in AidaDb.                                 |
| count             | Count records in AidaDb.                                                         |
| range             | Generates transactions for specified block range and executes them over StateDb  |
| state-hash        | Prints block hash for given block number                                         |
| block-hash        | Prints state hash for given block number                                         |
| exception         | Prints exceptions for given block number                                         | 
| print-table-hash  | Calculates hash of AidaDb table data                                             |
| print-prefix-hash | Prints hash of data inside AidaDb for given prefix                               |
| db-hash           | Prints db-hash (md5) of AidaDb. If this it is not present, it is generated       |
| dump-substate     | prints content in substates in json format                                       |

### Util-db info del-acc
Prints deletion info about an account in AidaDb.
```
./build/util-db info del-acc --aida-db /path/to/aida/db <blockNumFirst><blockNumLast>
```

### Util-db info count
Prints count of db components of given AidaDb.
```
./build/util-db info count --aida-db /path/to/aida/db --db-components ("all", "substate", "delete", "update", "state-hash", "block-hash", "exception") <blockNumFirst><blockNumLast>
```

### Util-db info range
Prints block range of db components of given AidaDb.
```
./build/util-db info range --aida-db /path/to/aida/db --db-components ("all", "substate", "delete", "update", "state-hash", "block-hash", "exception")
```

### Util-db info state-hash
Prints state hash of given block.
```
./build/util-db info state-hash --aida-db /path/to/aida/db <blockNum>
```

### Util-db info block-hash
Prints block hash of given block.
```
./build/util-db info block-hash --aida-db /path/to/aida/db <blockNum>
```

### Util-db info exception
Prints exception of given block.
```
./build/util-db info exception --aida-db /path/to/aida/db <blockNum>
```

### Util-db info print-table-hash
Prints hash of given components using decoded objects.
```
./build/util-db info print-table-hash --aida-db /path/to/aida/db --db-components ("all", "substate", "delete", "update", "state-hash", "block-hash", "exception")
```

### Util-db info print-prefix-hash
Prints hash of data inside AidaDb for given prefix.
```
./build/util-db info print-prefix-hash --aida-db /path/to/aida/db <prefix>
```

### Util-db info db-hash
Prints MD5 hash of AidaDb. If not present, it is generated.
```
./build/util-db info db-hash --aida-db /path/to/aida/db
```

### Util-db info db-hash
Prints content of substates within given range in JSON format.
```
./build/util-db info db-hash --aida-db /path/to/aida/db <blockNumFirst> <blockNumLast>
```

## Run Util-db metadata
```
./build/util-db metadata command [command options] [arguments...]
```

| command   | description                                  |
|-----------|----------------------------------------------|
| print     | Prints metadata of given AidaDb              |
| generate  | Generates new metadata for given chain-id    |
| insert    | Inserts key/value metadata pair into AidaDb  |
| remove    | Remove metadata from AidaDb                  |

### Util-db metadata print
Prints metadata of given AidaDb
```
./build/util-db metadata print --aida-db /path/to/aida/db
```

### Util-db metadata generate
Generates metadata for given AidaDb.
```
./build/util-db metadata generate --aida-db /path/to/aida/db
```

### Util-db metadata insert
Inserts new metadata pair into given AidaDb.
```
./build/util-db metadata insert --aida-db /path/to/aida/db <key><value>
```

### Util-db metadata remove
Removes metadata from given AidaDb.
```
./build/util-db metadata remove --aida-db /path/to/aida/db
```

## Run Util-db compact
Compacts a given database.
```
./build/util-db compact --target-db /path/to/database
```

## Run Util-db validate
Validates a given AidaDb.
```
./build/util-db validate --aida-db /path/to/aida/db
```

## Run Util-db priming
Primes database to given block.
```
./build/util-db priming --aida-db /path/to/aida/db <blockNum> --db-impl  <geth, carmen>
```