# Nested spans stop at the cell pipe

An unfinished triple-emphasis span, an HTML comment, a Templater block,
a nested `[` in link text, an unfinished template inside a code span,
or an unfinished JS string, comment, or regex inside a cell template
ends at the closing backtick, the next pipe, or the end of the row.
An escaped pipe stays inside.

| A | B |
| --- | --- |
| ***left | right |
| ___left | right |
| <!-- open | still |
| <% open | still |
| <% "open | still |
| <% 'open | still |
| <% `open | still |
| <% /* open | still |
| <% // open | still |
| <% foo = /open | still |
| <% { "open | still |
| `<% left | right |
| `<% left | right` |
| ***left \| right*** | x |
| <% "a \| b" %> | ok |
| <% foo \| bar %> | ok |
| [outer [inner | second |
| next | row |
| [outer [inner \| x] | y |
| next | *em* |

Text after: *emphasis* here.
