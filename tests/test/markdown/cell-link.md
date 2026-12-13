# Pipe inside a link in a table cell

A raw `|` splits the cell, including inside a link destination or label.
An escaped `\|` stays in the link. A paragraph keeps the pipe in the address.

| Case | Note |
| --- | --- |
| [text](a|b) | plain |
| next | row |
| [text](http://x) | ok |
| [ref][id] | ok |
| [open | cut |
| [text](a\|b) | tail |
| ![img](a|b) | x |
| [lab|el](http://x) | z |

A paragraph [text](a|b) keeps the pipe.
