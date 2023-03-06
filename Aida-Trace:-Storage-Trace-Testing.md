Aida-Trace is a storage tracing tool that collects real-world storage traces 
from block processing on the main net and stores them in a compressed file format.

A storage trace contains a sequence of storage operations with their contract 
and storage addresses and storage values. With the sequence of operations, 
the impact of block processing on the StateDB can be simulated in isolation without requiring 
any other components but the StateDB itself.
Storage operations include EVM operations to read/write the storage of an account, 
balance operations, and snapshot operations to revert modifications, among many other operations.
With a storage trace, a replay tool can test and profile a StateDB implementation 
under real-world conditions in complete isolation. 

With Aida, we can check the functional correctness 
of a StateDB design and implementation, and we can measure its performance.
Aida consists of several tools, including the world-state manager creating 
initial world-states from the mainnet for a block, and trace that records
and replays storage traces.

## Trace CLI
Trace cli tool provides storage trace recording and replaying functionality.
**Build**
`make trace` generates executable file ./build/trace

`trace` cli has two sub-commands

 - `record` records storage traces of specified block range
 - `replay` replays storage traces of specified block range


### Trace Record
**Run**

`./build/aida-trace record 5000000 5100000`
simulates transaction execution from block 5,000,000 to (and including) block 5,100,000 using [substate](github.com/Fantom-foundation/substate-cli). Storage operations executed during transaction processing are recorded into a compressed file format.

**Options**
 - `--chainid` sets the chain-id (useful if recording from testnet). Default: 250 (mainnet)`
 - `--cpuprofile` records a CPU profile for the replay to be inspected using `pprof`
 - `--disable-progress` disable progress report. Default: `false`
 - `--substatedir` sets directory containing substate database. Default: `./substate.fantom`
 - `--trace-dir` sets trace file output directory. Default: `./`
 - `--trace-debug` print recorded operations. 
 - `--workers` sets the number of worker threads.

### Trace Replay

**Run**

`./build/aida-trace replay --worldstatedir path/to/world-state 5050000 5100000`
reads the recorded traces and re-executes state operations from block 5,050,000 to 5,100,000. The tool initializes stateDB with accounts in the world state from option `--worldstatedir`. The storage operations are executed and update the stateDB sequentially in the order they were recorded.

**Options**

 - `--cpuprofile` records a CPU profile for the replay to be inspected using `pprof`
 - `--db-impl` select between `memory`, `geth`, `carmen` and `flat`. Default: `geth`
 - `--db-variant` select between implementation specific sub-variants, e.g. `go-ldb` or `cpp-file`
 - `--db-logging` enables the logging of each StateDB operation
 - `--db-shadow-impl` if set, a shadow DB implementation of the given type is running in parallel to the primary StateDB
 - `--db-shadow-variant` the variant to be used for the shadow StateDB instance, if enabled
 - `--disable-progress` disable progress report. Default: `false`
 - `--prime-random` randomize order of accounts in StateDB priming.
 - `--prime-seed` set seed for randomizing priming.
 - `--prime-threshold` set number of accounts written to stateDB before applying pending state updates.
 - `--profile` records and displays summary information on operation performance
 - `--substatedir` sets directory containing substate database. Default: `./substate.fantom`
 - `--tracedir` sets trace file directory. Default: `./`
 - `--trace-debug` print replayed operations.
 - `--updatedir` sets directory containing update-set database.
 - `--validate` validate the state after replaying traces.
 - `--workers` sets the number of worker threads.

### Trace Replay Substate

**Run**

`./build/aida-trace replay-substate 5050000 5100000`
reads the recorded traces and re-executes state operations from block 5,050,000 to 5,100,000. The storage operations are executed sequentially in the order they were recorded. The tool iterates through substates to construct a partial stateDB such that the replayed storage operations can simulate read/write with actual data.

**Options**

- `--carmen-schema` selects between various DB schemas used by Carmen for its current state, `0` (=implementation defined), `1`, `2`, `3`, ...
 - `--cpuprofile` records a CPU profile for the replay to be inspected using `pprof`
 - `--db-impl` select between `memory`, `geth`, `carmen` and `flat`. Default: `geth`
 - `--db-variant` select between implementation specific sub-variants, e.g. `go-ldb` or `cpp-file`
 - `--db-tmp-dir` the directory to use for the temporary StateDB, uses system default if empty
 - `--db-logging` enables the logging of each StateDB operation
 - `--db-shadow-impl` if set, a shadow DB implementation of the given type is running in parallel to the primary StateDB
 - `--db-shadow-variant` the variant to be used for the shadow StateDB instance, if enabled
 - `--disable-progress` disable progress report. Default: `false`
 - `--prime-random` randomize order of accounts in StateDB priming.
 - `--prime-seed` set seed for randomizing priming.
 - `--prime-threshold` set number of accounts written to stateDB before applying pending state updates.
 - `--profile` records and displays summary information on operation performance
 - `--skip-priming` if set, priming will be skipped and no data will be preloaded in the stateDB
 - `--substatedir` sets directory containing substate database. Default: `./substate.fantom`
 - `--tracedir` sets trace file directory. Default: `./`
 - `--trace-debug` print replayed operations.
 - `--validate` validate the state after replaying traces.
 - `--workers` sets the number of worker threads.