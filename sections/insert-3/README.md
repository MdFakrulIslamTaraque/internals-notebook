# The journey of INSERT 3

**When Postgres says "COMMIT ok", your row may not be in the table's file yet.**

Take the smallest table possible: `CREATE TABLE numbers (id int);`. No index, no primary key. Now insert one value, 3.

## Six words first

| Word | In plain words |
|---|---|
| **Disk** | Keeps data when the power is off. It is slow, and it hands data over in whole blocks, never one byte |
| **RAM** | Much faster than disk, and every byte has its own address. It empties when the power goes |
| **Page** | One 8 KB piece of a table's file on disk |
| **Buffer** | An 8 KB slot in RAM that holds a copy of a page. Postgres reads and changes rows here, not on the disk |
| **Log** | A running list of short notes saying what changed. New notes go at the end |
| **Checkpoint** | The moment when all the changed pages have been saved to the table files |

So a database does what a music player does with a song: it copies blocks from disk to RAM, then works in RAM. The hard
part is not losing anything when the RAM empties.

## Where does the 3 go?

![Six numbered steps from INSERT 3 to the table's file, explained below](./images/01-journey.svg)

1. **You run `INSERT 3`.**
2. **The page changes in RAM.** Postgres works on an 8 KB page. It pins the page so nobody can evict it, locks it so
   nobody else can change it, and writes the 3. The page is now "dirty": RAM knows something the disk doesn't.
3. **A short note goes into the log buffer.** The note says what changed. The log is called the write-ahead log, or WAL.
4. **At COMMIT, the note is saved to disk**, in a folder called `pg_wal`.
5. **Only now do you hear "COMMIT ok".** With default settings, Postgres waits for the note, but not for the page.
6. **Later, the page is saved to the table's file**, in the background.

## What does the page look like inside?

Say you insert 3, then 100, 0 and 2.

![The four numbered parts of an 8 KB page, explained below](./images/02-inside-the-page.svg)

1. **The page header** takes the first 24 bytes. It holds notes about the page, such as where the free space starts
   and ends.
2. **Rows fill the page from the bottom up**, in the order they arrive. Nobody sorts them. The 3 is a 4-byte number,
   but its row takes 32 bytes, because every row gets a header plus padding.
3. **Line pointers fill it from the top down.** Each one is 4 bytes and says where its row is, like a table of contents.
4. **Free space is what's left in the middle.** When it runs out, Postgres uses another page.

## What if the power goes?

![Six numbered steps from COMMIT ok, through a power cut, to getting the 3 back, explained below](./images/03-power-cut.svg)

1. **You heard "COMMIT ok".** The note is on disk, but the changed page isn't yet.
2. **The power goes.** Everything in RAM is gone, including the page.
3. **Postgres restarts and finds its last checkpoint**, the last point when every earlier change was known to be in the
   table files.
4. **It reads the log** from there.
5. **It repeats each note.** "Add 3" rebuilds the page in RAM.
6. **The 3 is back.**

> **Say it out loud:** why is it faster to save the note at COMMIT than to save the page?

<details>
<summary>Check your answer</summary>
<p>The notes are small and go one after another at the end of the log, and one disk flush can cover several
transactions. The changed pages are 8 KB each and scattered across many files.</p>
</details>

## Try it yourself

```sql
CREATE TABLE numbers (id int);
SELECT pg_relation_filepath('numbers'), pg_relation_size('numbers');  -- the file exists, 0 bytes
INSERT INTO numbers VALUES (3);
SELECT pg_relation_size('numbers');  -- 8192: one whole page for one small number
```

The file grows straight away, but only by a blank page. The 3 itself arrives later.

## Sources

PostgreSQL 18, read on 24 December 2026:

- [Write-Ahead Logging](https://www.postgresql.org/docs/18/wal-intro.html)
- [Checkpoints](https://www.postgresql.org/docs/18/wal-configuration.html)
- [Database page layout](https://www.postgresql.org/docs/18/storage-page-layout.html)
- [Rules for pins and locks](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/backend/storage/buffer/README) (source code notes)
- [The order of steps in a logged change](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/backend/access/transam/README) (source code notes)

The 226 rows per page is my arithmetic from the page layout: (8192 − 24) ÷ 36, rounded down.

[Back to the notebook](../../)
