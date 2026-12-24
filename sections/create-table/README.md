# What CREATE TABLE really does, with and without a key

**CREATE TABLE stores none of your data. It fills in a few rows in Postgres's own tables and makes an empty file.**

Those own tables are called the **system catalog**. They're ordinary tables with ordinary pages, so changes to them go
through the same buffers and the same log as your data.

## Without a key

```sql
CREATE TABLE numbers (id int);
```

<iframe src="../../drawings/index.html?d=create-table-no-key" title="CREATE TABLE without a key, in eight numbered steps, explained below" style="width:100%;height:520px;border:0"></iframe>

1. **You run the command.**
2. **Is the name free?** Postgres looks in `pg_class`. If this schema already has a `numbers`, it stops with an error.
3. **It makes an empty file**, 0 bytes, in the `base/` folder.
4. **`pg_type` gets 2 rows**, because every table can also be used as a data type.
5. **`pg_class` gets 1 row:** the table's name, its owner and its file number.
6. **`pg_attribute` gets 7 rows:** one for `id`, and six for hidden columns that every table has, such as `xmin` and
   `ctid`.
7. **`pg_depend` notes what depends on what**, so DROP knows what else has to go.
8. **COMMIT**, and other connections can see the table.

There is no 8 KB page yet. It comes with the first row.

## With a primary key

```sql
CREATE TABLE numbers (id int PRIMARY KEY);
```

Postgres enforces a primary key with a unique index, so it builds one for you, called `numbers_pkey`.

<iframe src="../../drawings/index.html?d=create-table-with-key" title="CREATE TABLE with a primary key, in eight numbered steps, explained below" style="width:100%;height:520px;border:0"></iframe>

1. **First, the table**, as above.
2. **`id` may not be null.** Since version 18, that rule gets its own row in `pg_constraint`.
3. **The index gets its own file.**
4. **`pg_class` gets 1 more row**, for the index.
5. **`pg_index` gets 1 row.** It links the index to its table and says that it's unique and primary.
6. **`pg_constraint` gets 1 row** for the primary key itself.
7. **The first page of the index is written.** It's called the metapage, and it says where the root of the tree is. For now
   it says: there isn't one.
8. **COMMIT.**

## Side by side

| | No key | Primary key |
|---|---|---|
| Files | 1, for the table | 2, for the table and the index |
| Table file | 0 bytes | 0 bytes |
| Index file | none | 8,192 bytes: the metapage |
| Can `id` be null? | Yes | No |
| Can 3 be in there twice? | Yes | No |
| Finding one row later | Read every page of the table | Go down the tree, then read one table page |
| Cost of each INSERT | One table page to change | A table page and an index page to change |

**Are the rows stored in key order now?** No. Only the index is in order. The table itself is still a heap. MySQL's InnoDB
is different: there, the rows are stored inside the primary key index itself.

## Look at it yourself

I haven't run these yet. They're for the version with a primary key.

```sql
SELECT relname, relkind, relfilenode FROM pg_class WHERE relname LIKE 'numbers%';
SELECT attname, attnum FROM pg_attribute WHERE attrelid = 'numbers'::regclass ORDER BY attnum;  -- expect 7 rows
SELECT pg_relation_size('numbers'), pg_relation_size('numbers_pkey');  -- expect 0 and 8192
```

> **Say it out loud:** you create an empty table with a primary key. Which files exist, and how big are they?

<details>
<summary>Check your answer</summary>
<p>Two files. The table's file is 0 bytes. The index's file is 8,192 bytes, because its metapage is written straight
away.</p>
</details>

## Sources

Read on 24 December 2026:

- PostgreSQL 18 source code: [creating a table](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/backend/catalog/heap.c) and [an index](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/backend/catalog/index.c), for the order of the steps, and [the first page of a B-tree index](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/backend/access/nbtree/nbtsort.c)
- [Where the files live](https://www.postgresql.org/docs/18/storage-file-layout.html)
- [The pg_constraint catalog](https://www.postgresql.org/docs/18/catalog-pg-constraint.html)
- [MySQL 8.4: how InnoDB stores rows](https://dev.mysql.com/doc/refman/8.4/en/innodb-index-types.html)

[Back to the notebook](../../) · Next: [Inserting one value](../insert-one-value/)
