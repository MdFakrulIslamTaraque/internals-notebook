# What a database does when it starts

**Before it answers a single query, Postgres reserves a big piece of RAM and checks whether it crashed last time.**

## Startup, step by step

<iframe src="../../drawings/index.html?d=startup" title="Postgres starting up, in nine numbered steps, explained below" style="width:100%;height:520px;border:0"></iframe>

1. **You start Postgres**, by hand, when the machine boots, or in a container.
2. **It reads its settings** from `postgresql.conf`.
3. **It locks the data folder** with a small file called `postmaster.pid`, so two servers can't use the same data.
4. **It reserves shared memory.** This is one area that every connection can see.
5. **It opens its port**, usually 5432. If you connect too early, you're told that the database is starting up.
6. **It starts two helpers**, the checkpointer and the background writer. Both save changed pages to disk.
7. **It checks the log.** After a crash, it repeats the changes that never reached the table files.
8. **It starts more helpers**, such as the WAL writer, which saves log notes, and autovacuum, which cleans up old rows.
9. **It's ready.** Each connection gets its own process.

## Who gets which memory?

Take a machine with 16 GB of RAM, and set `shared_buffers` to 1 GB.

<iframe src="../../drawings/index.html?d=memory-map" title="Seven numbered areas of memory, explained below" style="width:100%;height:500px;border:0"></iframe>

1. **shared_buffers** is the buffer pool: 1 GB cut into 131,072 slots of 8 KB. Each slot holds a copy of one page.
2. **wal_buffers** holds log notes that aren't on disk yet.
3. **Lock tables** record who is holding what.
4. **work_mem** is private memory for sorting and hashing. One query can use it several times over.
5. **The catalog cache** is where a connection remembers facts about tables it used recently.
6. **The OS page cache** belongs to Linux. It also keeps recently read files, so a page can be in RAM twice.
7. **Everything else** on the machine needs memory too.

## The settings worth knowing

| Setting | Default | Good to know |
|---|---|---|
| `shared_buffers` | usually 128 MB | The docs suggest starting at 25% of RAM on a machine used only for the database, so 4 GB out of 16. Changing it needs a restart |
| `wal_buffers` | automatic: 1/32 of `shared_buffers` | Stops growing at the size of one log file, usually 16 MB. With 1 GB of `shared_buffers` you get 16 MB, not 32 |
| `work_mem` | 4 MB | For each sort or hash, not for the whole server |

## Does Postgres take the whole 1 GB at once?

It reserves all of it at startup. But Linux usually hands out real RAM only when a page is first written to, so memory use
climbs as the pool fills. A freshly started database has an **empty** pool. That's why the first queries after a restart
are slower.

## Is it the same in MySQL?

The idea is, but the names and sizes differ. This is for MySQL 8.4 with InnoDB, its default storage engine:

| Job | Postgres | MySQL |
|---|---|---|
| Pages in RAM | `shared_buffers`, 128 MB | `innodb_buffer_pool_size`, 128 MB |
| Log notes in RAM | `wal_buffers`, up to 16 MB | `innodb_log_buffer_size`, 64 MB |
| Page size | 8 KB | 16 KB |

> **Say it out loud:** why are the first queries after a restart often slower?

<details>
<summary>Check your answer</summary>
<p>The buffer pool is empty, so pages have to be read in again. If the whole machine restarted, the operating system's
cache is empty too, so those reads go all the way to the disk.</p>
</details>

## Sources

Read on 24 December 2026:

- [PostgreSQL 18: memory settings](https://www.postgresql.org/docs/18/runtime-config-resource.html)
- [PostgreSQL 18: log buffer size](https://www.postgresql.org/docs/18/runtime-config-wal.html)
- [Postgres source: the startup order](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/backend/postmaster/postmaster.c)
- [Linux docs: how memory is handed out](https://docs.kernel.org/admin-guide/mm/concepts.html)
- [MySQL 8.4: InnoDB settings](https://dev.mysql.com/doc/refman/8.4/en/innodb-parameters.html)

[Back to the notebook](../../) · Next: [From an OS page to a database page](../pages/)
