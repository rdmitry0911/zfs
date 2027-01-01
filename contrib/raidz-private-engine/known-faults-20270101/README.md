# Known faults of the engine in the 13 November snapshot

**Who is affected:** only pools on which this engine (tigerblue77/zfs#4) was started *(read)*.

**1. Do not start it on a machine or a pool that you need.**

**2. It runs already: before any export or restart, look at `owners=`** ([records](#large-pools)):

```
echo POOL > /sys/module/zfs/parameters/zfs_pr19262_status
cat /sys/module/zfs/parameters/zfs_pr19262_status
```

If a `zpool` command hangs, do not run these: they can hang too *(read)*. An import needs 1.3 KB of memory per record *(read)*.

- **Above 60 million, or too little memory: do not export, do not restart.** No import works on this machine after that *(read)*. Copy off the running pool, most important files first; it can still [crash](#crash). Or install the [patched module](#patch) before the export; it imports such a pool, with 0.3 KB per record, 0.45 KB once it writes *(read)*.
- **Otherwise, if no disk has had errors:** `zpool export`, `zpool import -o readonly=on`, copy off.

**3. Something is wrong:** see the table.

**Limits:** emulated disks, small pools, Linux 6.8, mostly one run each. *(read)*: only read in the source. *(later tree)*: run on a newer version only.

**Normal import** (without `readonly=on`) of a pool with "old data", written before the engine was started:

- Turn off the import at boot before a restart.
- The normal import after an export must be done with the [patched module](#patch); without it that import can crash the machine.
- We have not tested the replay of the last synchronous writes with the patched module.

| What you see | What to do |
|---|---|
| **[Machine crashes](#crash)**, "stack guard page was hit" | Import read-only, copy off; keep the disks. |
| **[Import fails](#bad-disk-at-import)**, "I/O error", "destroy and re-create" | Do not re-create it. Copy the bad disk, import read-only with the copy. |
| [Import fails](#missing-disk), "devices is currently unavailable" | Connect the missing disk, or import read-only. |
| [Import fails](#refused-writes), "insufficient replicas" | Keep all disks as they are; connect every readable one. |
| [Import hangs](#full-pool) after a power cut | Restart (not tested), import read-only. |
| [Read-only import crashes too](#crash) | Keep the disks. A setting of `spl` can help, or the [patched module](#patch) *(read)*. |
| **[Pool suspended](#failing-disk)**, a disk has errors | Make it readable, `zpool clear`. No `zpool offline`; restart last. |
| [Pool suspended](#full-pool), disks healthy ([new pool](#burst)) | Restart (new pool: not tested), import read-only, copy off; keep the disks. |
| **[`zpool` hangs](#replace)** during a replace | Healthy disks: wait, possibly minutes. |
| [`zpool` hangs](#hanging-command) after `online` or `offline` | Only a restart helps. |
| **[A disk refused writes](#refused-writes)**, works again | First wait a minute, `zpool clear`, wait for the resilver. Then `zpool scrub`; with much [old data](#crash) [copy off before it](#refused-writes). |
| **[Pool full](#full-pool)**, or no space after the start | Keep plenty free; do not delete many small files at once. |
| **[Before a conversion](#conversion)** | Do not start one. |
| **[After a crash, last writes missing](#last-writes)** | Keep the disks; the writes may still be there. |

## Crash

Random writes, a conversion, and *(read)* reads, deletes and scrubs split old data into ever more ranges. At about 22,000 ranges the kernel crashes. A few hundred MiB in small blocks can be enough *(arithmetic)*; a fragmented pool can be there from the start *(read)*. `legacy=0` in the status: no old data left.

- A read-only import works, without the [last writes](#last-writes). A normal one crashes again.
- *(read)* Above about 65,000 ranges a read-only import crashes too; loading `spl` with `spl_kmem_alloc_max=4194304` helps up to about 262,000. Never set it for a normal import.
- Do not run `zpool checkpoint` *(read)*.

Ran twice each, 937 MiB in 8 KiB records: 6 minutes of random writes, a conversion. Read-only after the first: every record right.

## Bad disk at import

One unreadable sector in the engine's control records stops every import, read-only too, although all data is there.

- Copy the disk with `ddrescue`, disconnect the original, import read-only, copy off.
- Or import read-only without the disk.

Scrub and status do not show it.

## Failing disk

With all reads of one disk failing, the pool was suspended within four seconds; stock ran on.

- Make the disk readable, then `zpool clear`: nothing missing in five runs. If you cannot: after a completed conversion pull it, then `zpool clear`; before one, restart and import read-only without it. That copy lacks the [last writes](#last-writes): keep the failing disk too.
- No `zpool offline`, and no replacing of a healthy disk: before a completed conversion only a restart helped then. Replacing the failing disk worked with one bad sector, not with all reads failing.
- Restart last: before a completed conversion it lost the newest acknowledged write, 6 of 6 runs with one writer; with several writers it can be more *(read)*.

## Missing disk

Before a completed conversion, a missing disk suspends a pool that was imported again. Only a restart helps. Without the disk only a read-only import works *(later tree, 3 of 3)*. After a conversion it survives as many as `certified=` shows, but only if no disk was missing during it or since, and not during a replace. Otherwise count on the old parity ([why](#conversion)).

## Refused writes

RAIDZ1 of two disks; RAIDZ2 of three, RAIDZ3 of four *(read)*. The disk lacks part of the engine's catalogue; if the other dies, the pool can stop or be lost.

**In time:** the four steps of the table; no replace, export or restart before. With much old data, no scrub yet: export after the resilver, import read-only with both disks, copy off; only then import normally ([patched module](#patch)) and scrub.

**The other disk has died:**

- Pool still open: do not export or restart. Copy off.
- Suspended: connect the dead disk again, if readable, then `zpool clear`.
- Both readable: connect both (first copy a failing one) and import. Much old data: read-only, copy off. Otherwise wait until `zpool status` shows a resilver finished after the import, then scrub; if none has started after five minutes, scrub. A scrub before that resilver repairs nothing and cancels it, on stock too.
- Only the disk that refused writes is left: if FAULTED, `zpool import -o readonly=on -F` shows the state before the fault; if ONLINE, nothing opens it; keep the disks.
- Only the other one is left: read-only shows the state when it died.
- Never import either alone read-write.

Ran: without the scrub 51 of 92 synchronous writes were lost, as on stock.

## Replace

All writes stop while the engine copies its catalogue: 13 random reads per page, 13 minutes for 6,000 pages at 10 ms (after an import, `/proc/spl/kstat/zfs/dbgmsg` shows `pages=`). Do not export or restart before the end: if another disk is missing then, only a read-only import works.

**Refused while another disk is missing** ("one or more devices is currently unavailable"), on RAIDZ2 and RAIDZ3 too, and when one side of a special or log mirror is missing *(read)*. Bring the other disk back first. If both are dead, copy the data off: the pool still works, but cannot be repaired.

## Hanging command

`zpool online` or `offline` can hang the pool under heavy synchronous writes, once in about 18 cycles. After a restart nothing was missing.

## Full pool

- **Suspended, no disk failed:** filled to the end *(later tree, 2 of 37)*; many small files deleted when full *(later tree, 4 of 17)*; synchronous writes when nearly full (one run; there a read-only import worked, *later tree*). `zpool clear` does not last.
- **No space after the start:** half of the old data counts as used; from two thirds full, nothing is left. Deleting worked *(later tree)*.
- **Import hangs after a power cut**, pool nearly full (test hook). Read-only works.

## Burst

About 400 MiB of 16 KiB blocks (95 MiB of 4 KiB) at once suspend a new pool, with 20 GiB of memory or more. A used pool failed once: 1 GiB overwritten in one transaction group *(later tree)*.

## Conversion

- It can [crash](#crash) the machine, or stop for lack of space *(later tree)*.
- Trust `certified=`, not `state=converted`: above about 32 GiB a conversion ends early *(read)*.
- `certified=` comes too early if a returned disk is not yet repaired: a RAIDZ1 of three made RAIDZ2 could not be opened while the other two were away; with one back everything was there (one run). Count on the old parity; keep all disks.
- **Scrubbed right after an import with a returned disk?** On RAIDZ (stock too) that scrub repairs nothing and reports 0 errors; `certified=` then promises too much: with parity 3 and three disks gone the import failed. Scrub a second time, then repeat the convert command. Better: scrub only once `zpool status` says "resilvered" with a newer date.
- **Write errors on a disk during a resilver?** Remove their cause and scrub twice, as the first scrub can miss converted blocks; then repeat the convert command *(read)*.
- **Never to less parity** *(later tree)*. With a disk missing, `certified=` stays too high. A power cut can make the pool unopenable, data intact (5 of 15 images, slow disks): keep the disks.

## Last writes

A read-only import does not show the synchronous writes of the last seconds before a crash; nor does stock. A normal import of full copies of all disks shows them; disconnect the originals, use a spare machine. After a "stack guard page" crash this import needs the [patched module](#patch). A clean `zpool export` avoids this. The newest acknowledged writes [can be lost](#failing-disk).

## Large pools

*(read)* Every block written, read, deleted, scrubbed or converted gets a record. Above 67,108,863 records every import without the patch crashes, read-only too: 1 TiB of 16 KiB blocks, 512 GiB of 8 KiB.

Do not scrub. Copy off in time, by a read-only import. Its reads make records, in memory only: 19 GB for 1 TiB of 16 KiB blocks. If memory runs out, restart, import read-only again, copy the rest.

## Patch

**Patch for the 13 November tree, commit `14fce62`**

It repairs the crash in the cleanup pass (conversion, normal import) and, by our reading, failing imports above about 65,000 ranges or 67,108,863 records.

Not repaired (read from the source):
- A start above about 245,000 ranges suspends the pool.
- A nearly full pool above about 51,000 ranges, or a start after an interrupted start, can do the same.
- Large pools stay slow.
- Also: [Conversion](#conversion), [Bad disk at import](#bad-disk-at-import), [Failing disk](#failing-disk).

```
sha256sum er26-er29-13nov.patch
441e5d8cd52ef419fb533f6249fbcabc7bf8956cc317ebb1ea55448f4778f0ac
git checkout 14fce62427d76507fbbb9bbd077f56456770395e
git apply er26-er29-13nov.patch
```

Build, install, renew the initramfs. `/sys/module/zfs/srcversion` must equal `modinfo -F srcversion` of your build; ours can differ on another kernel.

If the import crashes the machine:
1. Copy the data off with a read-only import. The last synchronous writes are missing there.
2. Import normally with the patched module. This replays them (not tested by us).
3. Keep the disks until both are done. The very last acknowledged write can still be missing.

Tested once each, on emulated disks, RAIDZ1 of six, Linux 6.8, up to about 30,000 ranges: a conversion to its end, the import of a crashed pool, a crashed conversion finished. We read the data with two disks missing for one pair only.

The patch lies in this directory, `er26-er29-13nov.patch`.
