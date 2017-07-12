```elixir
iex> row = Webern.row([0, 2, 1, 3, 4, 6, 5, 7, 8, 10, 9, 11])
iex> Webern.to_lily(row, "row")
iex> matrix = Webern.matrix(row)
iex> Webern.to_lily(matrix, "matrix")
```

[row.ly](https://github.com/mikowitz/webern/tree/master/examples.row.ly)

[row.pdf]()
[matrix.ly]()
[matrix.pdf]()