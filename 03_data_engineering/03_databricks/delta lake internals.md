==combines the flexibility of data lakes with the reliability of data warehouses.==

### motivation behind delta lakes: the issue
data lakes provided a cheap flexible approach to store all raw data and query as needed but the lack of governance made quickly made data lakes into data swamps → no reliability features. 

this lead to problems:
- **no transactional guarantees:** no ability to roll back a failed/corrupt operation.
- **schema enforcement:** without a validation mechanism, bad data gets written and downstream processes break.
- **slow query performance:** without intelligent indexing, queries must scan entire datasets, wasting time and resources.
- **version control:** no version control or audit trails means there's no way to track changes or audit data modifications (for debugging or regulation compliance).

these issues made orgs maintain separate data warehouses alongside data lakes which meant having duplicate data, stale data, increased complexity and higher engineering overhead.

### how delta lakes fix the issue
==delta lakes ensure reliability through three features: ACID transactions, schema enforcement an evolution and comprehensive versioning.==

#### acid transactions
> ACID: Atomicity, Consistency, Isolation and Durability.

operations either get fully completed or not at all → reliability and integrity:
- no corruption
- no partial updates
- no inconsistencies

**every change to a delta table is recorded as a commit in json format within the transaction log creating a complete audit trail.**
the transaction log separates logical actions (metadata changes) from physical actions (data file changes) to make parquet files behave as mutable storage while maintaining performance benefits. this prevents corrupt writes, ensures consistent reads even during concurrent ops and enables reliable streaming and batch processing.

#### schema management
delta lake validates data types on every write operation when incompatible data attempts to write to a table, delta lake cancels the transaction. 

delta lake allows table schemas to be updated without rewriting data. this control of schema changes provides flexibility with structure, enabling organizations to protect data integrity while adapting.

#### versioning
- every write creates a new version of the table
- each version is saved with a version number and timestamp
- the transaction log maintains a complete history and can be used to query any previous version fo the data 
- you can roll back (`RESTORE`) and compare data across time periods (`VERSION AS OF` or `TIMESTAMP AS OF`)


### related
- [[data lake vs data warehouse vs data lakehouse]]