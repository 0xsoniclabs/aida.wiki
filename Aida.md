Aida is a testing infrastructure for Fantom's blockchain. The main purpose of Aida is to provide a testing fixture for new block-processing components such as StateDB databases and virtual machines. A StateDB database contains balances, nonce, code, and storage key-value pairs of accounts; a virtual machine can process smart contracts. In general, the block-processing of a blockchain evolves the state from one block/transaction to the next. This state transition is highly complex, and it the idea of Aida is to provide testing tools so that that it can be selected to test StateDB databases and virtual machines in isolation. Making the StateDB/Virtual Machine as the System Under Test (SUT), permits wider coverage and more targeted tests rather than performing integration tests/systems tests with the client, which contains block processing.  

![Aida Infrastructure](https://user-images.githubusercontent.com/14209113/225776545-9da90250-e79a-41e4-9de1-8430f989eb72.png)

The testing is performed with various tools and data sets. In the centre of the testing is the SubstateDB, which contains the
minimal information of the world-state for executing transactions in isolation. The fragment of the world-state that is needed for executing the transaction (a subset of storage key/value pairs, only contract information of the involved accounts, etc.) is called a 
substate. We record in the SubstateDB the substate before and after a transaction. 

We have built a variety of profiling/testing tools based on substate. However, the substate tools are insufficient to check the evolution of the whole state. Hence, we have built tools that can do this.
 
Aida tools have recorders, replayers and generating tools. The recorders have observations about the block processing in the mainnet.
The recorders are extended clients that store as a side-effect of their execution test data into the testDB. The testDB contains 
various key/value stores and files. After observing the execution with the recorder tools, we may need to amend the testDB 
with additional data. For this purpose, we have various generative tools. After the testDB is constructed, the block processing can be isolated via replayers.

Here is the list of tools performing tests and obtaining metrics: 
 - [`aida-runvm`](Aida-RunVM)
 - `aida-runarchive`
 - `aida-substate`
 - `aida-stochastic`
 - `aida-trace`

Here is the list of tools producing the testDB.
 - `aida-dbmerger`
 - `aida-worldstate`
 - `aida-updateset` 