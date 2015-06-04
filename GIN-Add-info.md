TODO
-----

- ginCompressPostingList()の中でaddInfoも処理して、「verbyteエンコーディングした値」「addinfo」のペアが順番にあるようなPostingListを作成する。
    - その後のGinFormTuple()では、引数で渡したPostingListを追加したIndexTupleを作成する。
