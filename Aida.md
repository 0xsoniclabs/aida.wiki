Aida is a testing infrastructure for Fantom's blockchain. The main purpose of Aida is to provide a testing fixture for new block-processing components. The block-processing components include the StateDB (a database containing balances, nonce, code, and storage key-value pairs of accounts), the virtual machine, and the block-processing that evolves the state from one block/transaction to the next. 

![Aida](https://user-images.githubusercontent.com/14209113/225543258-62a52cfe-25f9-42ce-b47d-f1148a2e58fd.png)

Aida tools are structured in such a way that recorders have observations in the Mainnet/Testnet and store their observations in the testDB. 
The testDB may consist of several key/value stores and files. 

Aida consists of a set of tools. Some tools are responsible for building the testDB - a database containing real-world blocks from the test- and mainnet running the tests. Other tools are responsible for testing the components for block processing. 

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