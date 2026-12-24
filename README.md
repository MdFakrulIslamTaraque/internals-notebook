# Database and OS internals, drawn by hand

I'm learning what happens inside a database and the operating system under it, one small question at a time.
Each page has a few moving drawings, a short explanation, and a question to answer out loud.

This notebook grows as I learn. Every claim is checked against the official docs or the source code, and linked.

## The basics

1. [Why reading and writing a disk is slow](./sections/disk-is-slow/)
2. [What a database does when it starts](./sections/startup/)
3. [From an OS page to a database page, and everything inside it](./sections/pages/)
4. [The buffer pool: pin, lock, dirty, flush](./sections/buffer-pool/)

## Creating a table and inserting a row

1. [What CREATE TABLE really does, with and without a key](./sections/create-table/)
2. [Inserting one value: the catalog check, then the write](./sections/insert-one-value/)
3. [The journey of INSERT 3](./sections/insert-3/), the short version
