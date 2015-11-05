```
create table hoge (col int);
create index hoge_idx on hoge using btree2 (col);
```

* 一番初めのページがSplitするタイミングは510個目のデータを入れた時。
```
最初のsplit後。
=# select blkno, count, sum(count) from bt2_page_counts('hoge_bt2') group by grouping sets((blkno), (count),());
 blkno | count | sum 
-------+-------+-----
     1 |       | 255
     2 |       | 256
     3 |       |   2
       |       | 513
       |     2 |   2
       |   255 | 255
       |   256 | 256
```

* 初めてROOTがSplitするタイミングは186458を入れる時。
```
=# insert into hoge select generate_series(1, 186457)
```
