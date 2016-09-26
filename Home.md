# Plan
## 10.0
### VACUUM
- **[Proposed]** Block-level parallel VACUUM
  - Implemented in **parallel-vacuum branch**
  - [Posted](https://www.postgresql.org/message-id/CAD21AoD1xAqp4zK-Vi1cuY3feq2oO8HcpJiz32UDUfe0BE31Xw%40mail.gmail.com) to CF1.
- **[Proposed]** Optimize VACUUM logic
  - Reduce the number of checking visibility map bits while vacuum.
    - **Already posted to hackers** -> **optimize_vacuum branch**
    - [Posted](https://www.postgresql.org/message-id/CAD21AoD1MEqz9-biWkfvErQ_S7meGqHSUoA6CfuDF93ik4SZrQ%40mail.gmail.com) to CF1
  - Avoid index cleanup vacuum when nothing changed (all pages are skipped). 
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
- **[WIP]** Verbose information of skipped frozen pages for manual vacuum.
  - Implemented patch.
- Allow VACUUM FULL and CLUSTER to update the visibility map
  - https://www.postgresql.org/message-id/20130112191404.255800@gmx.com
- Improve setting of visibility map bits for read-only and insert-only workloads
  - https://www.postgresql.org/message-id/20130906001437.GA29264@momjian.us
- Allow visibility map all-visible bits to be set even when an auto-ANALYZE is running
  - https://www.postgresql.org/message-id/24785.1325888715@sss.pgh.pa.us
- Consider having single-page pruning update the visibility map
  - https://www.postgresql.org/message-id/flat/2e78013d0812080456s2158fc9ex30f90250a3eadd5c%40mail.gmail.com#2e78013d0812080456s2158fc9ex30f90250a3eadd5c@mail.gmail.com

### Replication
- **[Proposed]** Improve multiple synchronous replication with quorum commit
  - Implemented in **quorum_commit branch**
  - [Posted](https://www.postgresql.org/message-id/CAD21AoAACi9NeC_ecm%2BVahm%2BMMA6nYh%3DKqs3KB3np%2BMBOS_gZg%40mail.gmail.com) to CF1

### FDW
- **[WIP]** 2PC for FDW
  - Implemented partially in **support_fdw_xact and 2pc_support_for_pgfdw branch**.

## Future
- Incremental backup based on tracing modified WAL like pg_rewind
- Improve btree index scan using abbreviated key
- REINDEX CONCURRENTLY
- Completely inverted text search

# Done
## 9.6
- Freeze Map
- Multiple synchronous replication
- pg_visibilitymap