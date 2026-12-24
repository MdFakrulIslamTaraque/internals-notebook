# Why reading and writing a disk is slow

**A disk never gives you one byte. It gives you a whole block, and your program waits for it.**

Everything a database does with memory exists to avoid that wait. So this is the place to start.

## One read, step by step

<iframe src="../../drawings/index.html?d=read-one-value" title="Reading one value, in five numbered steps, explained below" style="width:100%;height:480px;border:0"></iframe>

1. **The CPU needs one value**, for example the 3 in your table.
2. **Is it already in RAM?** If so, the CPU reads it by its address, like walking to a numbered seat in a stadium.
3. **Done.** No disk trip.
4. **If not, ask the disk.** The program asks the operating system, then waits.
5. **The disk reads a whole block**, and the block is copied into RAM. The next read of it is fast.

## How slow is slow?

| Where the data is | One small read | If RAM took 1 second |
|---|---|---|
| RAM | roughly 100 nanoseconds | 1 second |
| A fast server SSD | 60 to 65 microseconds | about 11 minutes |
| A hard disk at 7,200 turns a minute | 4.16 milliseconds, just waiting for the disk to turn | about 11 and a half hours |

The RAM figure is a rule of thumb, so read the last column as a feeling, not a measurement.

## Why is a hard disk slow?

It has moving parts. To read a block, it has to:

1. **Move the arm** to the right ring on the disk.
2. **Wait for the disk to turn** until the block is under the head. At 7,200 turns a minute, a full turn takes 8.3
   milliseconds, so the average wait is half of that.
3. **Read** the block as it passes. This part is quick.

Blocks that sit next to each other need only one wait. Blocks scattered around need a new wait each time. That is why
reading or writing **in order** is so much faster than jumping around.

## An SSD has no moving parts. Why is it still slow?

Reading still means a trip through the operating system, the drive's own small computer and the flash chips. Writing has
one more problem: **used flash can't be written over.** It has to be erased first, and only in big blocks.

<iframe src="../../drawings/index.html?d=ssd-rewrite" title="Changing data on an SSD, in six numbered steps, explained below" style="width:100%;height:420px;border:0"></iframe>

1. **Spot A holds a 3.** It's used, so it can't be changed in place.
2. **You change the 3 to a 4.** The drive looks for an empty spot.
3. **Spot B gets the 4.**
4. **Spot A is out of date**, but it still takes up space.
5. **Later, the drive tidies up.** It copies the good data out of the block.
6. **It erases the whole block.** The Linux docs give about 128 KB as a typical size for one. Only now can that space be
   used again.

So one small change can cause a lot of extra work inside the drive.

## Why can saving be slower than writing?

When a program writes to a file, Linux usually keeps the data in RAM and says "done". It's on disk only later. To be sure,
the program calls `fsync`, which means "push this to the disk, and don't come back until it's there". A database has to do
this when you COMMIT, and that wait is what you feel.

## What databases do about it

- **Keep used pages in RAM**, so most reads never reach the disk.
- **Read and write whole pages**, because the disk works in blocks anyway.
- **Write a log in order** at COMMIT, and save the scattered pages later.

> **Say it out loud:** you need one 4-byte number from an SSD. What actually gets read, and why?

<details>
<summary>Check your answer</summary>
<p>At least one whole block, because that is the smallest piece a disk hands over. The block goes into RAM, and the CPU
takes the 4 bytes from there.</p>
</details>

## Sources

Read on 24 December 2026:

- [Samsung PM9D3a datasheet](https://www.xfusion.com/wp-content/uploads/2025/11/PM9D3a-NVMe-U.2-Datasheet.pdf): SSD read time, one 4 KB read at a time
- [Seagate Exos X18 datasheet](https://www.seagate.com/content/dam/seagate/migrated-assets/www-content/datasheets/pdfs/exos-x18-channel-DS2045-4-2106US-en_US.pdf): hard disk waiting time
- [Linux docs on flash storage](https://docs.kernel.org/filesystems/ubifs.html): erasing in big blocks
- [Linux manual for fsync](https://man7.org/linux/man-pages/man2/fsync.2.html)
- [PostgreSQL 18: reliability](https://www.postgresql.org/docs/18/wal-reliability.html)

The RAM figure has no source here. The last column of the table is my own arithmetic.

[Back to the notebook](../../) · Next: [What a database does when it starts](../startup/)
