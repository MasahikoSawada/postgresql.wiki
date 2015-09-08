Design
=======

TODO
=====

- ginCompressPostingList()の中でaddInfoも処理して、「verbyteエンコーディングした値」「addinfo」のペアが順番にあるようなPostingListを作成する。
    - その後のGinFormTuple()では、引数で渡したPostingListを追加したIndexTupleを作成する。
- addInfoIsNullの値をどこに入れるか？
    - verbyteエンコーディングの第7ビットに入れていたが、今もその変更で問題ないか？
- GinPostingList型ではfirstと、それ以降(verbyteエンコーディングitems)で分かれているが、addInfoの扱いはどうするか？
    - firstのaddinfoだけ特別にfirst_addinfoとして格納する？または、「それ以降」にまとめて格納する？