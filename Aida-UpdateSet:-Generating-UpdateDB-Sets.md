### Generate an update-set database

**Run**

`./build/gen-update-set --worldstatedir path/to/world-state --updatedir path/to/updatedb 4564026 41000000 1000000`
generates piecewise update-sets (merges of output substates) at every 1000000 blocks starting from block 4564026 to block 41000000 and stores them in updateDB. SubstateAlloc of block 4564025 from the world state is reocrded as the first update-set if --worldstatedir is provided. The subsequence update-sets happen at block 5000000 and every 1000000 blocks afterwards. 

**Options**

 - `--substatedir` sets directory containing substate database. Default: `./substate.fantom`
 - `--updatedir` sets directory containing update-set database.
 - `--validate` validate the state after replaying traces.
 - `--worldstatedir` sets directory containing world state database.
 - `--workers` sets the number of worker threads.
