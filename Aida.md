Aida is a testing infrastructure for Fantom's blockchain. The main purpose of Aida is to provide a testing fixture for new block-processing components. The block-processing components include the StateDB (a database containing balances, nonce, code, and storage key-value pairs of accounts), the virtual machine, and the block-processing that evolves the state from one block/transaction to the next. The Aida system has a test-infrastructure that permits the testing of these components in isolation.

![Aida](https://user-images.githubusercontent.com/14209113/225546270-833ef755-05d8-4cf7-a03e-e6fd49b47ead.png)

Aida tools have recorders, replayers and generating tools. The recorders have observations about the block processing in the mainnet.
The recorders are extended clients that store as a side-effect of their execution test data into the testDB. The testDB contains 
various key/value stores and files. After observing the execution with the recorder tools, we may need to amend the testDB 
with additional data. For this purpose, we have various generative tools. After the testDB is constructed, the block processing can be isolated via replayers.

Here is the list of tools performing tests and obtaining metrics: 
 - `aida-runvm`
 - `aida-runarchive`
 - `aida-substate`
 - `aida-stochastic`
 - `aida-trace`

Here is the list of tools producing the testDB.
 - `aida-dbmerger`
 - `aida-worldstate`
 - `aida-updateset` 