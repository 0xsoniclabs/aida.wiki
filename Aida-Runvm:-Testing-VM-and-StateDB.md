### Run VM

**Run**

`./build/aida-runvm --updatedir path/to/updatedb --db-impl [geth/carmen/memory/flat] 4564026 5000000`
executes transactions from block 4,564,026 to 5,000,000. The tool initializes stateDB with accounts in the world state from option `--worldstatedir`. Each transaction calls VM which issues a series of StateDB operations to a selected storage system.

**Options**

 - `--archive` enable the recording of archive data
 - `--archive-variant` selects between different archive implementation variants. Options are empty (=implementation default), `ldb`, `sql`
 - `--carmen-schema` selects between various DB schemas used by Carmen for its current state, `0` (=implementation defined), `1`, `2`, `3`, ...
 - `--chainid` sets the chain-id (useful if recording from testnet). Default: 250 (mainnet)`
 - `--cpuprofile` records a CPU profile for the replay to be inspected using `pprof`
 - `--db-impl` select between `memory`, `geth`, `carmen` and `flat`. Default: `geth`
 - `--db-variant` select between implementation specific sub-variants, e.g. `go-ldb` or `cpp-file`
 - `--db-tmp-dir` the directory to use for the temporary StateDB, uses system default if empty
 - `--db-logging` enables the logging of each StateDB operation
 - `--db-shadow-impl` if set, a shadow DB implementation of the given type is running in parallel to the primary StateDB
 - `--db-shadow-variant` the variant to be used for the shadow StateDB instance, if enabled
 - `--disable-progress` disable progress report. Default: `false`
 - `--max-transactions` limit the maximum number of processed transactions, default: unlimited (`-1`)
 - `--memory-breakdown` display detailed memory usage breakdown after priming and after the EVM runs
 - `--prime-random` randomize order of accounts in StateDB priming.
 - `--prime-seed` set seed for randomizing priming.
 - `--prime-threshold` set number of accounts written to stateDB before applying pending state updates.
 - `--profile` records and displays summary information on operation performance
 - `--skip-priming` if set, priming will be skipped and no data will be preloaded in the stateDB
 - `--substatedir` sets directory containing substate database. Default: `./substate.fantom`
 - `--tracedir` sets trace file directory. Default: `./`
 - `--trace-debug` print replayed operations.
 - `--updatedir` sets directory containing update-set database.
 - `--validate` validate the state after replaying traces.
 - `--workers` sets the number of worker threads.
 - `--vm-impl` select between `geth` and `lfvm`. Default: `geth`
