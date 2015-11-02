```
create table hoge (col int);
create index hoge_idx on hoge using btree2 (col);
```

* 一番初めのページがSplitするタイミングは408個目のデータを入れた時。
```
最初のsplit後。
=# select blkno, count, sum(count) from bt2_page_counts('hoge_bt2') group by grouping sets((blkno), (count),());
 blkno | count | sum 
-------+-------+-----
     1 |       | 367
     2 |       |  42
     3 |       |   2
       |       | 411
       |     2 |   2
       |    42 |  42
       |   367 | 367
(7 rows)

```
