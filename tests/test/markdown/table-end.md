# A new block ends the table

A heading, list, or quote after a table is not a body row, even with a pipe.
Ordinary `a | b` still continues the table. A nested quote ends a quote table.

| A | B |
| --- | --- |
| body | row |
# Title | Notes

| A | B |
| --- | --- |
a | b
- item | with pipe

| A | B |
| --- | --- |
> quote | pipe

- | a | b |
  |---|---|
  | c | d |
- next | item

> | h1 | h2 |
> |---|---|
> | c | d |
> > nested | quote
> after | still quote
# After | quote
