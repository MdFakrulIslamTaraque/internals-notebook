# From an OS page to a database page, and everything inside it

**"Page" means two different things, and your 4-byte number ends up costing 36 bytes inside one of them.**

## Two kinds of page

An **OS page** is how the operating system hands out RAM. On an ordinary Intel or AMD machine running Linux, it's 4 KB. A
**database page** is how Postgres cuts up its files. It's 8 KB.

<iframe src="../../drawings/index.html?d=page-sizes" title="One database page, two OS pages and sixteen sectors, explained below" style="width:100%;height:470px;border:0"></iframe>

1. **One Postgres page** is 8,192 bytes. Postgres always works with a whole one.
2. **The first OS page** covers half of it.
3. **The second OS page** covers the other half. Linux doesn't know that the two belong together.
4. **On disk**, the same page is sixteen sectors of 512 bytes.

**Why does this matter?** If the power goes while a page is being saved, half of it can be new and half old. Postgres
guards against this. The first time a page changes after a checkpoint, a full copy of the page goes into the log. After a
crash, that copy replaces the broken page.

## What does a page look like after one row?

This is the first page of `numbers`, right after inserting 3.

<iframe src="../../drawings/index.html?d=page-after-one-row" title="The four numbered parts of a page holding one row, explained below" style="width:100%;height:525px;border:0"></iframe>

1. **The page header** takes the first 24 bytes.
2. **Line pointer 1** takes the next 4. It says that the row starts at byte 8160 and is 28 bytes long.
3. **Free space** is everything in between.
4. **Row 1** sits at the very end of the page.

The next row goes just above row 1, and its pointer goes just below pointer 1. When the two sides meet, the page is full.

## Part 1: the page header

| Field | Bytes | What it's for |
|---|---|---|
| lsn | 8 | The position in the log of the last change to this page |
| checksum | 2 | Shows whether the page got damaged on disk |
| flags | 2 | Three yes or no facts: there are unused pointers, the page is full, every row is visible to everyone |
| lower | 2 | Where the free space starts. Here, 28 |
| upper | 2 | Where the free space ends. Here, 8160 |
| special | 2 | Where the extra area at the end starts. Indexes use it; ordinary tables don't, so here it's 8192 |
| page size and version | 2 | 8 KB, and which layout this is |
| prune xid | 4 | A hint that there may be old rows to clean up |

## Part 2: a line pointer

It's only 4 bytes, or 32 bits, split into three pieces:

- **Offset, 15 bits:** where the row starts.
- **State, 2 bits:** unused, normal, dead, or "go to another pointer instead".
- **Length, 15 bits:** how long the row is.

**Why not point straight at the row?** Rows can move inside a page during cleanup. An index remembers "page 0, pointer 1",
and pointer 1 stays where it is. Only the offset inside it changes.

## Part 3: free space

It's simply the gap between `lower` and `upper`. To find a page with enough room, Postgres keeps a **free space map**, a
small extra file for each table. The map uses one byte per page, so it stores a rough amount, not an exact one.

## Part 4: a row

Postgres calls a stored row a **tuple**. Most of a small one is header.

<iframe src="../../drawings/index.html?d=inside-one-row" title="The ten numbered parts of a stored row, explained below" style="width:100%;height:490px;border:0"></iframe>

1. **xmin**, 4 bytes: which transaction inserted it.
2. **xmax**, 4 bytes: which transaction deleted or locked it. Zero for a new row.
3. **cid**, 4 bytes: which command inside that transaction.
4. **ctid**, 6 bytes: the row's own address. After an UPDATE, it points to the newer version.
5. **infomask2**, 2 bytes: the number of columns, plus a few flags.
6. **infomask**, 2 bytes: more flags, such as "has a null".
7. **hoff**, 1 byte: how far to skip to reach the data.
8. **The null map**: which columns are null. This row has none, so its byte is only padding.
9. **Your 3**, 4 bytes.
10. **Padding**, 4 bytes, because rows start at a multiple of 8.

**Why does a row need xmin and xmax?** They let Postgres decide who can see which version of a row. A DELETE doesn't
remove the row. It only fills in xmax, and the space is cleaned up later.

## The full bill for one small number

24 for the header + 4 for the 3 + 4 of padding = 32 bytes. Add 4 for the line pointer, and it's **36 bytes**. So one page
holds (8192 − 24) ÷ 36 = **226 rows**, rounded down.

## Look at it yourself

These need a superuser. I haven't run them yet.

```sql
CREATE EXTENSION pageinspect;
SELECT lower, upper, special FROM page_header(get_raw_page('numbers', 0));  -- expect 28, 8160, 8192
SELECT lp, lp_off, lp_len, t_xmin, t_xmax, t_ctid, t_hoff
FROM heap_page_items(get_raw_page('numbers', 0));  -- expect 1, 8160, 28, …, 0, (0,1), 24
```

> **Say it out loud:** why do rows start at the bottom of the page and pointers at the top?

<details>
<summary>Check your answer</summary>
<p>Nobody knows in advance how many rows will fit, because rows have different lengths. Growing from both ends leaves all
the free space in one piece in the middle, for either side to use.</p>
</details>

## Sources

PostgreSQL 18, read on 24 December 2026:

- [Database page layout](https://www.postgresql.org/docs/18/storage-page-layout.html)
- Source code: [the page header](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/include/storage/bufpage.h), [the line pointer](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/include/storage/itemid.h) and [the row header](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/include/access/htup_details.h)
- [The free space map](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/backend/storage/freespace/README) (source code notes)
- [Half-written pages](https://www.postgresql.org/docs/18/wal-reliability.html)
- [Linux docs: memory pages](https://docs.kernel.org/admin-guide/mm/concepts.html)

The byte positions are my own arithmetic from those layouts.

[Back to the notebook](../../) · Next: [The buffer pool](../buffer-pool/)
