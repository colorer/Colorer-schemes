# Colorer HRC Reference

Read when you need detail beyond [SKILL.md](SKILL.md). For a full file template and MIT footer, use [examples.md](examples.md).

## Prototype

In `base/hrc/proto.hrc`, near related entries. `link` is relative to `hrc/`:

```xml
<prototype name="mytype" group="main" description="My Language">
    <location link="base/mytype.hrc" />
    <filename>/\.ext$/i</filename>
    <firstline>/^#!/</firstline>
</prototype>
```

Prefer one `<filename>` regexp that lists all extensions for the type (`/\.(kt|kts)$/i`). A second `<filename>` is fine when the pattern is a full name (`/^meson\.build$/i`), not as a way to attach a fake `weight`.

## Prototype weights

Autodetect (`chooseFileType`) sums every matching `<filename>` and `<firstline>` on the prototype. Highest sum wins; **ties keep the first prototype in `proto.hrc`**.

| Element | Default `weight` |
|---------|------------------|
| `<filename>` | **2** |
| `<firstline>` | **1** |

- **Firstline always scores**, even when the filename did not match. (A comment in the engine about “content only after filename > 0” is stale.)
- The CLI concatenates about the first 4 lines / 500 bytes (`default` type’s `firstlines` / `firstlinebytes`) and runs each firstline RE on that blob. A firstline **without `^`** can match anywhere in the blob; several firstline rules on the same type **add up**.
- Type `default` has `<filename weight='1'>//</filename>` and matches every name. A unique extension at default 2 already beats it.

**Do not set `weight` on a unique extension.** `weight="5"` / `"10"` does not “make autodetection more reliable” if nothing else claims that name.

Raise `weight` only when you have counted a real competitor:

1. Another type’s **filename** matches the same path (shared extension, `\.txt$`, …), or
2. Another type’s **firstline** sum is ≥ 2 **and** that type is listed **earlier** in `proto.hrc` (ties go to the earlier entry).

Existing justified examples: `.ss` / `.twig` (10 vs a shared suffix), `CMakeLists.txt` (3 vs `text`’s `.txt`), yaml (10), json (3), `.Rproj` (3 vs xml’s `\w*proj`). Unjustified: extra weight on `.pyi`, `.scss`, `.prisma`, `.vue` — default filename 2 already beat qml/cpp/pascal `firstline` (1).

When a firstline steals a file that has **no** filename rule (`.pyi` → qml `import`, `.scss` → cpp `//`, `.ipynb` → pascal `{`), the fix is to **add `<filename>`**, not to inflate `weight`.

Do not write `\.Rproj` or `\.rproj`: `\R` is not a letter (the chooser fails to compile) and `\r` is a carriage return. Put the first letter in a group or class: `/\.(rproj)$/i`, `/\.(Rmd|qmd)$/i`. xml’s `/\w*proj$/` already claims `*.csproj` and also `*.Rproj` — beat it with `weight="3"`, do not reuse xml.

## `<block>` region numbering

For start `/(keyword)(\()/`, end `/(\))/`:

| Attr | Meaning |
|------|---------|
| `region00` | whole `start` match |
| `region01` | 1st capture in `start` |
| `region02` | 2nd capture in `start` |
| `region10` | whole `end` match |
| `region11` | 1st capture in `end` |

First digit: `0` = start, `1` = end. Second digit: capture index (`0` = entire match).

```xml
<block start="/(require)\s*\(\s*$/"
       end="/^\s*\)\s*$/"
       scheme="requireBlock"
       region00="Symbol" region01="Keyword" region10="Symbol"/>
```

## Nested blocks (`close-nested`)

Default is `no` (any value other than `yes` is `no`). An inner match beats the enclosing block's `end`, unless that inner node is `priority="low"`. On a nested `<block>`, `priority` applies only to its **start**. An inner **end** always beats an outer **end**.

`content-priority="low"` lowers every node of the **direct** content scheme, so the outer `end` wins against those nodes. It does not close blocks those nodes have already opened. An unclosed string or comment in an embedded language stays open through the host delimiter and the rest of the file.

`close-nested="yes"` makes this block's `end` a hard boundary for its direct content and for every block still open inside it. Use it when a foreign scheme sits inside a delimiter that scheme does not know (a Markdown fence, `</script>`, a heredoc marker).

When that `end` matches:

- Direct content cannot consume the match, even if `content-priority` is omitted. Tokens stop before it.
- Every block still open inside is force-closed at the match start. Those blocks do not emit their own `end` regions.
- Each `def:PairStart` a force-closed block opened gets a zero-width `def:PairEnd` there, including when the pair's start and end use different group numbers. Bracket match does not pair the inner start with the host end.
- This block then closes normally, and its `end` regions are emitted.

On the same column the outermost `close-nested` end wins, including over an inner block's own `end`. An inner `end` that matches **earlier** still closes that inner block normally, and its end regions are painted.

`content-priority="low"` is not a substitute. Pair them when the embedded scheme's own tokens should also yield to the delimiter: `content-priority` for the direct scheme, `close-nested` for blocks that scheme opens.

```xml
<block start="/^```python\s*$/"
       end="/^```\s*$/"
       scheme="python:python"
       content-priority="low"
       close-nested="yes"/>
```

An unclosed `"""` inside the fence stops at the closing fence. Without `close-nested` the python string scheme stays open and the fence is string content. Catalog example: `base/hrc/misc/markdown.hrc`, scheme `fencedLang`.

## Colorer CLI

After `./build.sh base`:

| Command | Purpose |
|---------|---------|
| `./bin/colorer -c ./_build/base/catalog.xml -lt` | List types |
| `./bin/colorer -c ./_build/base/catalog.xml -ht FILE [-t TYPE] [-o out.html]` | Tokenized HTML |

## Default regions

`def:Keyword`, `def:String`, `def:Number`, `def:Comment` / `def:LineComment`, `def:Symbol`, `def:Error`, `def:PairStart` / `def:PairEnd`.

## Regexp notes

- Line-bound except `<firstline>`.
- `/.../ix` — case-insensitive + extended whitespace.
- Escape in attributes: `&quot;`, `&lt;`, `&gt;`, `&amp;`.
- `<entity name="foo" value="…"/>` → `%foo;`.
- Full syntax: [hrc-ref.md](hrc-ref.md) (Appendix A).
