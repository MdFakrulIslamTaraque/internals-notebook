# The buffer pool: pin, lock, dirty, flush

**Postgres never changes your row on the disk. It changes a copy in RAM, and saves that copy later.**

## Buffer, page, heap, stack: who is who?

| Word | What it is | Where it lives |
|---|---|---|
| **Page** | 8 KB of a table or index file. It's the content | On disk, with a copy in RAM when it's needed |
| **Buffer** | An 8 KB slot that holds one page at a time. It's the container | RAM, shared by all connections |
| **Heap** (in Postgres) | All the pages of a table, with rows in no particular order | The table's file |
| **Heap** (in programming) | Memory that a program asks for when it needs it, such as space to build a row | RAM, private to one process |
| **Stack** | Memory for the functions running right now. It grows on each call and shrinks on each return | RAM, private to one process |

The two heaps share a name and nothing else. In a database interview, "heap" usually means the table's pages.

**One example with all of them:** the 3 lives in a **page** of the table's **heap**. To change it, Postgres copies that
page into a **buffer**. The code doing the work keeps track of its function calls on its **stack**, and builds the new row
in its private **heap memory**.

## How does Postgres find a page?

<iframe src="../../drawings/index.html?d=find-a-page" title="Finding a page in the buffer pool, in seven numbered steps, explained below" style="width:100%;height:520px;border:0"></iframe>

1. **A connection needs a page**, say page 0 of `numbers`.
2. **It looks up the page's tag:** which file, and which page number.
3. **Found?** Pin it and use it. No disk trip.
4. **Not found?** Pick a slot: a free one, or one that nobody has used lately.
5. **If the old page in that slot is dirty**, save it first.
6. **Read our page in**, from the operating system's cache or the disk.
7. **Pin it and use it.**

**How does it pick a slot when none is free?** Each buffer has a small counter that goes up when it's used, to 5 at most. A
"clock hand" goes round the buffers and takes one off each counter it passes. The first unpinned buffer at zero is reused.
So busy pages stay, and forgotten ones leave.

## What happens to a page when a row is written?

<iframe src="../../drawings/index.html?d=life-of-a-change" title="A change from pin to disk flush, in nine numbered steps, explained below" style="width:100%;height:520px;border:0"></iframe>

1. **Pin.** "I'm using this one, leave it." Like calling "leave it" to your badminton partner. The page can't be thrown out
   of RAM.
2. **Lock.** Nobody else may read or change the page while it's half written.
3. **Write the row** at the bottom and its pointer at the top.
4. **Mark it dirty.** RAM is now ahead of the disk.
5. **Add a note to the log buffer**, `wal_buffers`. It's still in RAM.
6. **Stamp the page** with the note's number, then release the lock and the pin.
7. **COMMIT** adds its own note: this transaction is final.
8. **Flush the log.** Push it to disk and wait. Only now do you hear "COMMIT".
9. **Later, save the page** to the table's file. The checkpointer or the background writer usually does it.

## Pin or lock?

| | Pin | Lock on the page |
|---|---|---|
| Protects against | The page being thrown out of RAM | Others seeing a half-finished change |
| How many at once? | Many connections can pin the same page | Many readers, or one writer |
| Which comes first? | The pin | The lock, on a page you've already pinned |

## What does "flush" mean?

Pushing data from RAM to the disk and waiting until it's really there. There are two kinds, and mixing them up is the
classic mistake:

- **Flushing the log** happens at COMMIT. The notes are small and go one after another, so it's quick.
- **Flushing the pages** happens later. They're 8 KB each and scattered over many files.

**The rule between them:** a page's log note must be on disk before the page itself is. That is the "write-ahead" in
write-ahead log (WAL).

The log can also be flushed before any COMMIT, when the log buffer fills up or when the WAL writer wakes up.

> **Say it out loud:** a page is dirty and the power goes. Is the committed row lost?

<details>
<summary>Check your answer</summary>
<p>No. With default settings, its log note reached the disk before you heard "COMMIT". On restart, Postgres reads the log
and makes the change again.</p>
</details>

## Sources

PostgreSQL 18, read on 24 December 2026:

- [Buffers, pins, locks and the clock hand](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/backend/storage/buffer/README) (source code notes)
- Source code: [what a buffer's tag holds](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/include/storage/buf_internals.h) and [inserting a row](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/backend/access/heap/heapam.c), for the order of the steps
- [Write-ahead logging](https://www.postgresql.org/docs/18/wal-intro.html)
- [Linux docs: heap and stack memory](https://docs.kernel.org/admin-guide/mm/concepts.html)

[Back to the notebook](../../) · Next: [What CREATE TABLE really does](../create-table/)
