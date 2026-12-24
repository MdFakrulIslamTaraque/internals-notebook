# Inserting one value: the catalog check, then the write

**Before Postgres touches a single page of your table, it asks its own catalog a list of questions about it.**

```sql
INSERT INTO numbers VALUES (3);
```

## Part 1: the catalog check

<iframe src="../../drawings/index.html?d=catalog-check" title="The catalog check, in nine numbered steps, explained below" style="width:100%;height:520px;border:0"></iframe>

1. **The command arrives** as plain text.
2. **Is it valid SQL?** This is grammar only. The catalog isn't used yet.
3. **Which schema?** You didn't name one, so Postgres tries each schema in `search_path`, in order.
4. **Is there a table called `numbers`?** It looks in `pg_class`, by name and schema.
5. **Lock the table**, lightly. Others can insert at the same time, but nobody can drop it under you.
6. **Which columns?** `pg_attribute` says there's one, `id`, and it's an integer.
7. **Does the 3 fit?** It's already an integer. If the value had another type, Postgres would look for a way to convert it.
8. **Are you allowed?** Your right to insert is stored with the table in `pg_class`. This is checked when the command starts
   running.
9. **All clear.** Go and write it.

## Which mistake is caught where?

| You type | Caught by | Has a page of your table changed? |
|---|---|---|
| `INSRT INTO numbers …` | The grammar check | No |
| `INSERT INTO nubmers …` | The table lookup | No |
| `VALUES ('abc')` | The type check | No |
| You have no permission | The permission check | No |
| `VALUES (NULL)` with a primary key | The NOT NULL check, just before the write | No |
| A second 3 with a primary key | The unique check in the index | **Yes.** The row is already in the table, and is left behind as dead space |

## Does it read the catalog from disk every time?

No, that would be far too slow. It tries three places in order:

1. **The connection's own cache**, in private memory. If you used this table a moment ago, the answers are here.
2. **The buffer pool.** Catalog tables have pages too, and popular ones are usually in RAM.
3. **The disk**, only if both miss.

If someone changes the table, for example by adding a column, Postgres tells the other connections to forget what they
remembered. A new connection starts with an almost empty cache, so its first query does a little more work than its second.

## Part 2: the write

This is the table without a key.

<iframe src="../../drawings/index.html?d=write-the-row" title="Writing the first row, in nine numbered steps, explained below" style="width:100%;height:520px;border:0"></iframe>

1. **Check the rules**, such as NOT NULL.
2. **Build the row** in private memory: a 24-byte header, then the 3.
3. **Which page has room?** Try the last page used, then ask the free space map.
4. **There is no page yet**, so the file grows by one blank 8 KB page, and that page gets its header.
5. **Pin and lock the page** in the buffer pool.
6. **Write the row and its pointer**, and mark the page dirty.
7. **Add a note to the log buffer**, and stamp the page with the note's number.
8. **COMMIT** flushes the log to disk.
9. **You hear "COMMIT".** The page itself is saved to the table's file later.

If you don't write BEGIN and COMMIT yourself, Postgres commits for you at the end of the INSERT.

## Part 3: the extra work with a primary key

<iframe src="../../drawings/index.html?d=insert-with-key" title="The extra work with a primary key, in eight numbered steps, explained below" style="width:100%;height:520px;border:0"></iframe>

1. **The row goes into the table first**, at page 0, slot 1.
2. **Open the index** and read its first page to find the root.
3. **There's no root yet**, so Postgres makes one page that is the whole tree: the root and the only leaf.
4. **Is 3 already there?** This is the unique check.
5. **No**, so add an entry: the key 3, and the address of the row.
6. **Log that too.** The index is made of pages, and they need the same protection.
7. **COMMIT.** One flush covers both.
8. **If 3 was already there**, the command fails, and the row from the first step is left as dead space until it's cleaned
   up.

After this one INSERT, the table is 8,192 bytes and the index is 16,384: the metapage and the root.

> **Say it out loud:** you run `INSERT INTO numbers VALUES (3)`. What does Postgres have to know before it can write
> anything, and where does it look?

<details>
<summary>Check your answer</summary>
<p>Which table you mean (<code>search_path</code>, then <code>pg_class</code>), which columns it has
(<code>pg_attribute</code>), whether the value fits their types (<code>pg_type</code>), and whether you're allowed
(permissions in <code>pg_class</code>). Most of that is usually already in memory.</p>
</details>

## Sources

PostgreSQL 18, read on 24 December 2026:

- Source code: [finding and locking the target table](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/backend/parser/parse_clause.c) and [searching the schemas in order](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/backend/catalog/namespace.c)
- Source code: [the catalog cache](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/backend/utils/cache/syscache.c)
- Source code: [the order of rules, table and indexes](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/backend/executor/nodeModifyTable.c)
- Source code: [finding a page with room](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/backend/access/heap/hio.c) and [writing the row](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/backend/access/heap/heapam.c)
- Source code: [making the first root page of an index](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/backend/access/nbtree/nbtpage.c)
- [What the table lock allows](https://www.postgresql.org/docs/18/explicit-locking.html)

The file sizes are worked out from the source, not measured.

[Back to the notebook](../../) · The short version: [The journey of INSERT 3](../insert-3/)
