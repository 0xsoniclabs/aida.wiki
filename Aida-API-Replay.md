### Run API Replay

#### Run
`--archive --archive-variant leveldb --api-recording path/to/api-recording --db-impl carmen --db-src-dir path/to/statedb/with/archive --db-variant cpp-file --substatedir path/to/substate 8999000 9000000` executes recorded requests into StateDB with block range between **8999000-9000000** and compares its results with results recorded on *https://rpcapi.fantom.network/.* Every returned result that does not match the recorded result will be logged with appropriate information about the request. \
**Requests need to be in block range of given StateDB otherwise they will not be executed.**
#### Options
* `--archive` to express we need archive.
* `--archive-variant` selects between different archive implementation variants.
* `--api-recording` path to file with recordings.
* `--chainid` choose chain id.
* `--db-impl` selects between different StateDB implementations.
* `--db-src-dir` path to StateDB with archive.
* `--db-variant` selects between different StateDB implementation variants.
* `--log` log level.
* `--substatedir` path to Substate.
* `--verbose` logs every executed request params. _Solely for debugging purpose._
* `--workers` number of workers.

