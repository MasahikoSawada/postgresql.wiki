# Plan
## 10.0
### VACUUM
- **[WIP]** COPY FREEZE and PD_ALL_VISIBLE
  - [Discussion](https://www.postgresql.org/message-id/flat/CAMkU%3D1w3osJJ2FneELhhNRLxfZitDgp9FPHee08NT2FQFmz_pQ%40mail.gmail.com#CAMkU=1w3osJJ2FneELhhNRLxfZitDgp9FPHee08NT2FQFmz_pQ@mail.gmail.com)
  - Also set visibility map both bits.
  - Implemented in **copy_freeze_and_vm branch** with update.
- **[WIP]** Read Only Table
  - IOW, completely frozen table which never require VACUUM.
  - Implemented in **read_only_table branch**
  - Maybe post to CF2.
- **[WIP]** Consider a more compact data representation for dead tuple locations within VACUUM
  - https://www.postgresql.org/message-id/4646E544.7020706@enterprisedb.com
  - Implemented in **vacuum_bit_map branch**
  - Currently using hash map and bit map.
  - Maybe post to CF2.
- Allow VACUUM FULL and CLUSTER to update the visibility map
  - https://www.postgresql.org/message-id/20130112191404.255800@gmx.com
- Improve setting of visibility map bits for read-only and insert-only workloads
  - https://www.postgresql.org/message-id/20130906001437.GA29264@momjian.us
- Allow visibility map all-visible bits to be set even when an auto-ANALYZE is running
  - https://www.postgresql.org/message-id/24785.1325888715@sss.pgh.pa.us
- Consider having single-page pruning update the visibility map
  - https://www.postgresql.org/message-id/flat/2e78013d0812080456s2158fc9ex30f90250a3eadd5c%40mail.gmail.com#2e78013d0812080456s2158fc9ex30f90250a3eadd5c@mail.gmail.com

### Replication

### FDW
- **[WIP]** 2PC for FDW
  - Implemented partially in **support_fdw_xact and 2pc_support_for_pgfdw branch**.

## Idea
- Changing replication connection on wal receiver without restarting.
- heap_prune_page sets visibility map.
- Synchronous replication and logical replication
- Allow specifying the combined set of priority method and quorum method.
- Incremental backup based on tracing modified WAL like pg_rewind.

# Record
|Category|Feature|Version|Status|Remarks|
|:------:|:-----:|:-----:|:----:|:-----:|
|Vacuum|Freeze Map|9.6|Committed||
|Replication|Multiple Sync Replication|9.6|Committed||
|Replication|Quorum-based synchronous replication|10.0|Committed||
|Vacuum|Optimize vacuum logic|10.0|Rejected|This didn't improve the vacuum speed as expected.|
|Vacuum|Parallel Vacuum|10.0|Move to PG11|Got some feedbacks|
|Vacuum|Cleanup index threshold|10.0|In progress||
|Vacuum|Report skipped frozen pages by manual vacuum|10.0|In progress||
|Sharding|2PC on FDW|10.0|In progress||
