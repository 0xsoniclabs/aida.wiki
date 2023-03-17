The substate tools use a variety of commands to replay and profile transactions. 

 - replay                executes full state transitions and checks output consistency
 - gen-deleted-accounts  executes full state transitions and records suicided accounts
 - storage-size          returns the change in storage size by transactions in the specified block range
 - code                  write all contracts into a database
 - code-size             reports code size and nonce of smart contracts in the specified block range
 - dump                  returns content in substates in json format
 - address-stats         computes usage statistics of addresses
 - key-stats             computes usage statistics of accessed storage locations
 - location-stats        computes usage statistics of accessed storage locations
 - db                    A set of commands on substate DB
