# Known faults of the engine in the 13 November snapshot

**Who is affected:** only pools on which this engine (tigerblue77/zfs#4) was started *(read)*.

**1. Do not start it on a machine or a pool that you need.**

**2. It runs already: before any export or restart, look at `owners=`** ([records](#large-pools)):

```
echo POOL > /sys/module/zfs/parameters/zfs_pr19262_status
cat /sys/module/zfs/parameters/zfs_pr19262_status
```

**Wherever this page says to copy off the running pool, copy slowly:** one reader, `rsync --bwlimit=10m`, for many small files `2m` *(arithmetic)*, and no backup or other heavy load beside it. Fast reading [suspended a healthy pool](#scrub) after 5.6 seconds; one reader at 9 MB/s read everything (one run each, 8 KiB records). Slow copying does not prevent the [crash](#crash): a file of 938 MiB written at random crashed the machine after 29 seconds at 10 MB/s (one run). Copy the most important files first, large disk images last. After that crash a read-only import showed every record right. Where the list below forbids a restart, for example after a `zpool reguid`, such a crash can close the pool for good *(read)*.

If a `zpool` command hangs, do not run these: they can hang too *(read)*. An import needs 1.3 KB of memory per record *(read)*.

- **Above 60 million, or too little memory: do not export, do not restart.** No import works on this machine after that *(read)*. Copy off the running pool, most important files first; it can still [crash](#crash). Or install the [patched module](#patch) before the export; it imports such a pool, with 0.3 KB per record, 0.45 KB once it writes *(read)*.
- **Do not export either, and do not restart, if one of these has happened:** a [smaller disk](#smaller-disk) was put in; [`zpool reguid`](#reguid); the engine was [started during a RAIDZ expansion](#start-during-an-expansion). An export can close such a pool: it did so after a smaller disk and a scrub, after a reguid, and in some of the pools where the engine was started during an expansion. Copy off the running pool.
- **On Proxmox, before any export or restart:** `pvesm set STORAGE --disable 1` for every storage on this pool. Otherwise its status service tries a normal import of a missing pool again, about every 10 seconds *(read)*.
- **Otherwise, if no disk has had errors:** stop all writing, delete nothing to make room, turn off the import at boot, then `zpool export`, `zpool import -o readonly=on`, copy off. On a full pool, or one with much split-up [old data](#crash), the export can hang or crash the machine *(read)*: then reset it and go on with the read-only import, never with a normal one.

**3. Never do this with a pool of this engine** (stopping the conversion does not change it):

- **Add a disk to the RAIDZ** (`zpool attach`, RAIDZ expansion), at any time: it can be accepted, and then the pool [stopped within a second](#added-disk), in use or idle, and no import opened it (one run each).
- **Start the engine while a RAIDZ expansion runs**: it is accepted, the pool stays online, and [files were lost](#start-during-an-expansion), also older ones; afterwards the running pool can be the only way to the data.
- **Start the engine on a RAIDZ pool with sectors above 4 KiB** (`zdb -C POOL | grep ashift` shows 13 or more): it is not refused, and by the source the pool then hangs until the machine is reset *(read)*.
- **Replace a missing disk with a smaller one**, even slightly smaller, after a restart or import without it: it is accepted, and then the pool [no longer imports](#smaller-disk) (one run).
- **`zpool reguid`**: the pool goes on running, but [no import works](#reguid) after it, with or without writes in between (one run each).
- **Import it with a ZFS that lacks this engine**, for example from an old initramfs at boot *(read)*: normally refused, but not always. A pool made by stock ZFS, with a special device and no `zpool export` since the engine's start, was accepted for writing after a simulated power cut once the label reads of its data disks were made 300 ms slower (one run); with equal disks, or data disks 20 ms slower, it was refused (10 of 10 tries). None of 8,192 synchronously written blocks was readable then, nor afterwards with the engine's module, which read all of them on an untouched copy of the same disks. If it has happened, [act at once](#opened-without-the-engine). *(read)*: also possible with a second data, dedup or log vdev (with a log disk it was refused in 13 of 13 tries), and never refused on a pool version below 5000. **One command closes this gap** on a pool of version 5000 or higher: `zpool set comment=x POOL` (any text; it replaces an existing comment). After it stock refused the same kind of pool, cut the same way, 3 of 3 times (one run); after a finished conversion it did so without the command (one run). Not if one of the three things in point 2 has happened. After a crash, import only if `/sys/module/zfs/parameters/zfs_pr19262_status` exists: without that file the loaded ZFS lacks the engine. At boot that comes too late: turn off the import at boot beforehand, and renew the initramfs each time you install the module *(read)*.
- **Scrub it, or read it fast, while much data from before the engine's start is left** (`legacy=` in the status is not 0): a [scrub suspended a healthy pool](#scrub) about one second after it began, eight readers at once (96 MB/s) after 5.6 seconds, both without any write (one run each). So no backup of the running pool either. **Debian, Ubuntu and Proxmox start a scrub by themselves on the second Sunday of each month:** switch it off in `/etc/cron.d/zfsutils-linux` *(read)*, and any timer of your own.
- **`zpool initialize POOL DISK`**: zed took the healthy disk out of the pool after 15 seconds. No data was lost, and `zpool clear` brought it back. The disk is not initialized, although the status says 100 % (one run).

**4. Something is wrong:** see the table.

**Limits:** emulated disks, small pools, Linux 6.8, mostly one run each. *(read)*: only read in the source. *(later tree)*: run on a newer version only.

**Normal import** (without `readonly=on`) of a pool with "old data", written before the engine was started:

- Turn off the import at boot before a restart. On Proxmox that is the storage ([see point 2](#known-faults-of-the-engine-in-the-13-november-snapshot)) and, if it exists, the unit `zfs-import@POOL.service` *(read)*.
- The normal import after an export must be done with the [patched module](#patch); without it that import can crash the machine.
- We have not tested the replay of the last synchronous writes with the patched module.
- Is the pool perhaps damaged? Try the read-only import first. A normal import that fails late does not come back (one run); other `zpool` commands on the machine then hang too *(later tree)*, and only a reset ended it. Turn off the import at boot first, or it hangs again there *(read)*.

| What you see | What to do |
|---|---|
| **[Machine crashes](#crash)**, "stack guard page was hit" | Import read-only, copy off; keep the disks. |
| **[Import fails](#bad-disk-at-import)**, "I/O error", "destroy and re-create" | Do not re-create it. Copy the bad disk, import read-only with the copy. |
| **[Import fails](#smaller-disk)**, "invalid vdev configuration", after a replace or a copy (after `zpool attach`: [see there](#added-disk)) | Disconnect the **new**, smaller disk, import, replace it with a full-size one. Works only if no scrub ran after the replace, a scheduled one included. Otherwise keep all disks: a later version can open the pool. |
| **[Engine started during an expansion](#start-during-an-expansion)**, with or without unreadable files | Hold the expansion, stop writing, copy off the running pool, see there. No export, no restart, no scrub. If it is no longer imported: only read-only. |
| **[A smaller disk is in, pool still running](#smaller-disk)** | No export, no restart, no scrub; switch scheduled scrubs off. Copy off first, then replace it with a full-size one. |
| **[Import fails](#reguid)** after `zpool reguid`, "insufficient replicas", "destroy and re-create" | Do not re-create it. Keep all disks as they are. |
| **[A ZFS without the engine has opened the pool](#opened-without-the-engine)**, files cannot be read | Stop all writing at once, do not import it with that ZFS again; see there. |
| [Import fails](#missing-disk), "devices is currently unavailable" | Connect the missing disk, or import read-only. During a replace: [see there](#replace). |
| [Import fails](#refused-writes), "insufficient replicas" | Keep all disks as they are; connect every readable one. |
| [Import hangs](#full-pool) after a power cut | Restart (not tested), import read-only. |
| [Read-only import crashes too](#crash), "NULL pointer dereference" | Keep the disks. A setting of `spl` helps, or the [patched module](#patch) (one run each). |
| **[Pool suspended](#failing-disk)**, a disk has errors | Make it readable, `zpool clear`. No `zpool offline`; restart last. |
| **[`zpool` hangs](#added-disk)** after `zpool attach`, pool suspended | Reset the machine, import nothing, copy all disks first. |
| [Pool suspended](#full-pool), disks healthy ([new pool](#burst), [after a scrub](#scrub), [after a replace](#replace)) | Restart (new pool: not tested), import read-only, copy off; keep the disks. |
| **[Another disk fails](#replace)** during a replace | Do not export or restart. First `zpool detach` the **new** disk. |
| **[`zpool` hangs](#replace)** during a replace | Kernel log says "has been suspended": turn off the import at boot, reset the machine, import read-only, copy off. Otherwise, with healthy disks: wait, possibly minutes. |
| [`zpool` hangs](#hanging-command) after `online` or `offline` | Only a restart helps. |
| **[A disk refused writes](#refused-writes)**, works again | With more than about 12,000 old files larger than one record [copy everything off first](#refused-writes), slowly. Then wait a minute, `zpool clear`, wait for the resilver. Then `zpool scrub`; with much [old data](#crash) copy off before it. |
| **[Pool full](#full-pool)**, or no space after the start | Keep plenty free; do not delete many small files at once: that suspended a pool only 72 % full, and can also [crash the kernel](#crash). |
| **[Before a conversion](#conversion)** | Do not start one. |
| **[After a crash, last writes missing](#last-writes)** | Keep the disks; the writes may still be there. |

## Crash

Random writes, a conversion, deletes, reads, and *(read)* scrubs split old data into ever more ranges. At about 22,000 ranges the kernel crashes. Reading alone is enough: one slow reader, front to back, over 938 MiB of 8 KiB records written at random crashed the machine after 295 MB; about 29,750 random reads of 8 KiB did it too. Every record read before the crash was right (one run each). Removing small files is enough: a *later tree* with the same fault crashed after about 30,000 files removed at random places, without a conversion (one run). A few hundred MiB in small blocks can be enough *(arithmetic)*; a fragmented pool can be there from the start *(read)*. `legacy=0` in the status: no old data left.

- A read-only import works, without the [last writes](#last-writes). A normal one crashes again.
- Above about 65,000 ranges a read-only import crashes too, with "NULL pointer dereference" in the kernel log. Loading `spl` with `spl_kmem_alloc_max=4194304` helped at about 75,000 (one run), up to about 262,000 *(read)*. Never set it for a normal import: that crashed all the same.
- Do not run `zpool checkpoint` *(read)*. If there is one: a rewind works only with `zpool import -o readonly=on --rewind-to-checkpoint` *(read)*. Files cloned with `cp --reflink` and deleted since the checkpoint can be lost after it, on stock too (one run, engine not started).

Ran twice each, 937 MiB in 8 KiB records: 6 minutes of random writes, a conversion. Read-only after the first: every record right.

## Bad disk at import

One unreadable sector in the engine's control records stops every import, read-only too, although all data is there.

- Copy the disk with `ddrescue` onto a disk with [at least as many bytes](#smaller-disk), disconnect the original, import read-only, copy off.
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

**In time:** the steps of the table; no replace, export or restart before. The resilver after `zpool clear` reads all old metadata, however short the absence was, and can [suspend the pool](#scrub) if there is much of it *(read)*. So with more than about 12,000 old files larger than one record copy off first, although the pool stays one disk short for longer. With much old data, no scrub yet: export after the resilver, import read-only with both disks, copy off; only then import normally ([patched module](#patch)) and scrub.

**The other disk has died:**

- Pool still open: do not export or restart. Copy off.
- Suspended: connect the dead disk again, if readable, then `zpool clear`.
- Both readable: connect both (first copy a failing one) and import. Much old data: read-only, copy off. Otherwise wait until `zpool status` shows a resilver finished after the import, then scrub; if none has started after five minutes, scrub. A scrub before that resilver repairs nothing and cancels it, on stock too.
- Only the disk that refused writes is left: if FAULTED, `zpool import -o readonly=on -F` shows the state before the fault; if ONLINE, nothing opens it; keep the disks.
- Only the other one is left: read-only shows the state when it died.
- Never import either alone read-write.

Ran: without the scrub 51 of 92 synchronous writes were lost, as on stock.

## Replace

**With `legacy=` in the status not 0, copy off first, slowly.** A replace gives a record to every old block that touches the disk, and to all old metadata, as a [scrub](#scrub) does: with 120,000 old records of 8 KiB, all disks healthy and nothing writing, the pool was suspended 1.4 seconds after the command, and `zpool replace` hung (one run). It cannot be slowed down. It can also [crash](#crash) the machine *(read)*. If the kernel log says "has been suspended": turn off the import at boot, as that is a normal one, reset the machine, then only a read-only import, and copy off; all 120,000 records were right (one run). The way back described under [Scrub](#scrub) does not work here: a resilver cannot be stopped with `zpool scrub -s`, and it starts again with each normal import *(read)*.

All writes stop while the engine copies its catalogue: 13 random reads per page, 13 minutes for 6,000 pages at 10 ms (after an import, `/proc/spl/kstat/zfs/dbgmsg` shows `pages=`). Do not export or restart before the end: if another disk is missing then, only a read-only import works.

**Another disk fails while a replace runs** (RAIDZ1 of three, one run each): no data was lost, but the replace does not end *(later tree)*, and after a restart only a read-only import works. Stock ends the replace.

- **Still running:** do not export or restart. `zpool detach POOL NEW-DISK` cancels the replace. Then give the new disk the place of the failed one: `zpool replace POOL FAILED-DISK NEW-DISK`. Replace the first disk after that.
- **Restarted, import refused:** `zpool import -o readonly=on` showed every file. If the failed disk still answers, connect it: the normal import worked, and the replace ended by itself. Otherwise copy off.

On RAIDZ1 of two disks, RAIDZ2 of three, RAIDZ3 of four: replace a disk only while all the others are there and resilvered. If another one goes and the old disk then refuses writes, a power cut can cost the last synchronous writes without a message *(read)*.

**A replace is refused while another disk is missing** ("one or more devices is currently unavailable"), on RAIDZ2 and RAIDZ3 too, and when one side of a special or log mirror is missing *(read)*. Bring the other disk back first. If both are dead, copy the data off: the pool still works, but cannot be repaired.

## Hanging command

`zpool online` or `offline` can hang the pool under heavy synchronous writes, once in about 18 cycles. After a restart nothing was missing.

## Full pool

- **Suspended, no disk failed:** filled to the end *(later tree, 2 of 37)*; many small files deleted when full *(later tree, 4 of 17)*; 30,000 small files, 572 MiB, deleted beside four writers on a pool 72 % full, after less than 30 seconds (one run each on two later trees; read-only, checked on one, every acknowledged write was there); synchronous writes when nearly full (one run; there a read-only import worked, *later tree*). `zpool clear` does not last. After a restart the next write stopped it again, unless a large file had been deleted first, and the newest synchronous write was missing once *(both: later tree)*. So copy off read-only.
- **No space after the start:** half of the old data counts as used; from two thirds full, nothing is left. Deleting worked *(later tree)*.
- **Import hangs after a power cut**, pool nearly full (test hook). Read-only works.
- **`zfs rollback`, `zfs receive -F` or destroying a linked clone** can suspend an almost full pool if several GB were overwritten since the snapshot, from about 3 GB in 16 KiB blocks *(read)*. Do not run them on such a pool. Happened anyway: restart, import read-only, copy off. In one run a normal import opened the pool as well, with the command undone and every file we compared right *(later tree)*.
- **Volumes of virtual machines after a conversion from one parity to two:** `refreservation` no longer covers a thick volume, because new blocks can take up to twice the room it was reckoned for. If the pool then fills up, the guest's writes can fail with "no space", overwrites included *(13 November: read; later tree: run)*. `refreservation=auto` sets the same value again *(read)*. Right after the conversion, while the pool has room, raise it for each thick volume, and again after every change of `volsize`:

  ```
  zfs get -Hp -o value refreservation POOL/VOLUME
  zfs set refreservation=<that value x factor> POOL/VOLUME
  ```

  Factor 2 on three disks, 1.5 on four and more. With it a 64 MiB volume was overwritten completely on a full pool, without it only 144 of 4,096 blocks (three disks; factor 2 with 16 KiB blocks, 1.5 was enough with 8 KiB; one run each, *later tree*; other widths are arithmetic). It takes the difference from the free room. On a full pool the command fails with "size is greater than available space".

## Burst

About 400 MiB of 16 KiB blocks (95 MiB of 4 KiB) at once suspend a new pool, with 20 GiB of memory or more. A used pool failed once: 1 GiB overwritten in one transaction group *(later tree)*.

## Scrub

A scrub gives every old block a record. On a new pool of the engine the catalogue is small, and too many records in one transaction group suspend the pool, as with a [burst](#burst) of writes. RAIDZ1 of six, 1.17 GiB used, about 120,000 records of 8 KiB from before the start, 7 GiB of memory: the first `zpool scrub` visited 117,556 blocks at once, the pool was suspended within about a second, and the command hung (one run). All disks were healthy.

- **How much is too much:** about 24,500 old blocks in one transaction group, normally 5 seconds, while the catalogue is new *(read)*. That is reading at 20 MB/s with 4 KiB blocks, 40 MB/s with 8 KiB, 80 MB/s with 16 KiB. Eight readers at 96 MB/s with 8 KiB records suspended the pool; one reader at 33 MB/s and one at 9 MB/s, with a write every second beside it, did not, and read everything (one run each). Blocks count, not bytes, and only the first touch of a block: what has been read once adds nothing.
- **The status shows how much room is left:** about `pages_capacity=` × 24 − `owners=` old blocks still fit at once *(read)*. The catalogue grows with use, so the first seconds after the start are the worst.
- **A resilver does the same,** after a [replace](#replace) (one run) and after a short absence of a disk *(read)*. By the source each old block that it repairs gets a record, and so does all old metadata on the RAIDZ that it reads on its way: two records for each file larger than one record, two for 32 small files, two for 1,024 blocks of a large file or volume.
- **`zpool attach` to a special, dedup or log mirror** starts such a resilver *(read)*. It is harmless if all metadata has been on the special device since the pool was created, or on a small pool: fewer than about 12,000 files larger than one record, or 96 GiB in 8 KiB blocks. Otherwise first read all old data once, slowly (below). But do not put it off for long if only one disk of a special mirror is left: if that one dies, the pool is lost. Never use `zpool attach -s`: it starts a scrub at its end.
- **After such a stop:** restart, `zpool import -o readonly=on`, copy off. Every one of 120,000 records was right, after a scrub, after fast reading and after a replace (one run each). Where [no import works](#known-faults-of-the-engine-in-the-13-november-snapshot) any more, only slow reading avoids this stop; it can still [crash](#crash) the machine (one run). A read-only import keeps its records in memory only, so fast reading does no harm there *(read)*. **No normal import after a scrub, and turn off the import at boot:** if the scrub was already stored on the disks, the import goes on with it; it suspended the pool again and hung (one run). In another run, where it was not stored, the import worked.
- **Way back to a pool that can be written,** after the copy, a `zpool export` of the read-only pool and a restart (one run, from the restart on):

  ```
  echo 1 > /sys/module/zfs/parameters/zfs_scan_suspend_progress
  zpool import POOL
  zpool scrub -s POOL
  echo 0 > /sys/module/zfs/parameters/zfs_scan_suspend_progress
  ```

  The first line has to come before the import; in the run it was set while the module was loaded. The pool then took writes for a minute, all 120,000 records were right, and the next import needed no setting. It is no repair: the next scrub or fast reading stops the pool again.
- **If a scrub cannot wait:** first read all old data once, slowly, with all snapshots, volumes and unmounted datasets; what was not read still comes at once *(read)*. After that a scrub went through with 0 errors (one run). Check the status before the scrub: `legacy=` divided by 8 KiB (by 1 KiB on disks with 512-byte sectors, `ashift` 9) must be below `pages_capacity=` × 24 − `owners=` *(read)*. Only if `owners=` plus the number of old blocks stays below 60 million and the memory is enough for 1.3 KB each at the next import *(read)*. Not with large images written at random: this reading itself caused the [crash](#crash) (one run).

## Added disk

After `zpool attach` of a disk to the RAIDZ the pool was suspended within a second, before the command returned, so there is no time for an export. `zpool status` and `zpool clear` then hang, for other pools on the machine too *(read)*; the kernel log says that the pool has been suspended. Only a reset ended it. Before the reset, save the last writes of the other pools with `sync -f MOUNTPOINT` for each file system (it returned in 0.2 seconds, and the file was there after the reset; one run); a plain `sync` or a normal reboot may hang *(read)*. No import opened the pool: normal, read-only, `-F`, `-FX`, without the new disk (RAIDZ1 of three, 13 November module).

The data was still on the disks: copies of them could be opened after a repair by hand, every older file right, one of the 25 newest synchronous writes wrong. Nothing reports that one, a scrub was clean: check the files written last. That repair needs labels which any later write to the disks can destroy. So run no `zpool clear`, no `zpool labelclear` and no import on the originals, turn off the import at boot, and copy all disks first.

## Start during an expansion

The engine was started while a RAIDZ expansion ran. The commands succeeded and the pool stayed online, but files can become unreadable, older ones too. In three runs writing ended with "No space left on device" on a pool that had been 57 % full.

**1. The pool is imported: do not export, do not restart.**

- If `zpool status` says that the expansion is in progress, hold it, as root, and do not let it go on again:

  ```
  echo 1 > /sys/module/zfs/parameters/raidz_expand_max_reflow_bytes
  ```

  The "copied" amount must stop growing. The setting holds expansions of other pools too *(read)* and is gone after a restart.
- **A restart can cost all files, the older ones too:** a normal import without the setting, like the one at boot, let the expansion run on to its end, and in two of two pools no file could be reached in the end. Prepare for an unplanned restart now: write `options zfs raidz_expand_max_reflow_bytes=1` into `/etc/modprobe.d/zfs-hold.conf` (the name must end in `.conf`), renew the initramfs, and turn off the import at boot *(read)*. Given to the module as it was loaded, the setting held the expansion in both runs. Remove the file once you have given up the pool, or no RAIDZ expansion on this machine will get on. If the machine boots from this pool, start another system instead and import read-only *(read)*.
- Stop all writing: files written after the hold can be lost at once. Copy everything off now, slowly (10 MB/s), the most important files first, in one pass: in one run a second reading ten seconds later had lost one more older file. On the same pool an export never gave more files than this first pass.
- Do not start a scrub: it reads everything too *(not run)*. ZFS starts one itself when the expansion ends; its errors may be the first sign.

**2. It is no longer imported:** `zpool import -o readonly=on`, copy off. After a restart this cost nothing by itself (two pools). No normal import: without the setting above it cost everything in two of two pools. With the setting, of seven pools four lost nothing more, two lost 1 and 12 more files, and in one the import never came back. After the expansion had ended, one normal import cost nothing, one never came back, one was refused.

**3. Keep the disks as they are, and do not create a new pool on them.** Of the lost files written since the engine's start most were still whole on the raw disks (1,153 of 1,233 in eight pools). Of the older ones 62 of 95 were, all in two pools; in five others none was. Every later write overwrites more. There is no tool yet that gets them back.

**What the runs gave** (pools 57 % full, 560 older files, one run per figure; on two nearly empty pools no older file was lost):

| Expansion when the files were read | Older files lost | Written since the start, lost |
|---|---|---|
| held at 5, 6 and 12 %, after the start | 0, 0 and 0 | 9 of 37, 0 of 36 and 0 of 38 |
| held at a third, before the start | 0 (nothing written), 2 (after an export), 10 (12 after an export) | –, 0 of 230, 0 of 329 |
| 61 % | 0 and 4 | 2 of 780 and 2 of 787 |
| 81 % | 5 (37 after an export) and 5 (after an export) | 242 of 705 and 396 of 776 |
| ended | 5, 5 and 30 (after an export) | 420 of 677, 422 of 637 and 110 of 136 |
| ended, slower disks, started at 22 % and 51 % | 0 and 0 | 4 of 34 and 0 of 117 |

- Holding does not make the older files safe. Why some pools lost older files and others did not is not known.
- **After the expansion had ended, the pool can be closed for good by an export, a restart or a power cut.** Of five such pools three could not be imported read-only ("insufficient replicas", all disks there). On one of them a normal import was refused too, also from a copy of its disks taken while it still ran; on another `-F`, read-only `-FX` and `-T` to one older state ("one or more devices is currently unavailable"). The fourth opened, but its file system did not ("I/O error"). The fifth opened with the losses above.
- On a pool that opened read-only, `-F` and `-FX` brought no more files.
- Engine started after the expansion had ended: all files were right (one run).
- Lost files gave a read error, never wrong content. `zpool status -v` names them only after they have been read or scrubbed; until then it says "No known data errors".

## Smaller disk

A new disk of the same nominal size can be a little smaller. Compare the sizes in bytes before a replace or a copy: `blockdev --getsize64 DISK`.

If the conversion is complete and the pool was imported without the old disk, a slightly smaller disk is accepted. After the next export or restart the import fails with "invalid vdev configuration", read-only and with `-F` too (converted RAIDZ1 of six). *(read)*: the same after a copy of a disk onto a smaller one, and after a smaller disk was put in just before the engine was started.

If the old disk was open at any time since the last import, a smaller one is refused, with the misleading message "already in replacing/spare config" (several runs). Nothing is changed then. **Do not export and import to get around it.**

- **Import refused:** disconnect the new, smaller disk and no other. The pool then opened writable with every file right (one run). Replace the missing disk with one of full size; after that it opened with all disks. If the conversion was not complete, only a read-only import without that disk is left *(read)*.
- This works only if the disks were not opened again while the pool was running. A scrub does that as it starts: after one, nothing opened the pool, with or without the small disk (two runs). `zpool online`, `reopen`, `clear` or `autoexpand=on` can do the same *(read)*. **Keep all disks then, the data is not lost:** a later version of the engine, not published yet, opened all four pools that we had kept, each with every byte right. Refused imports do no harm (five before it worked).
- Disconnecting another disk instead does not help: the pool opens, but is refused again once it has all its disks (one run). A scrub at that point closes the right way too *(read)*.
- **Pool still running with the smaller disk:** do not export, restart, scrub or change a property; switch scheduled scrubs off. Copy the data off now: it is readable, and after the next export it may not be. Then replace the smaller disk with one of full size. Done at once, this saved the pool (one run). If a scrub has run since, it no longer helps (one run): do not export, copy off.

## Reguid

After `zpool reguid` the pool was refused by every import we tried, although the data is still on the disks (one run with 8 MiB of writes after it, one without). Setting the old guid back at once, before any write, saved the pool; after 8 MiB of writes it did not (one run each).

- **Still running:** do not export or restart. Copy the data off now, slowly (10 MB/s); the pool can stop later *(read)*.
- **Import refused:** nothing in this snapshot opens it. Keep all disks; ignore the advice to destroy and re-create the pool.

## Opened without the engine

Once a ZFS without the engine had opened the pool for writing, none of 8,192 blocks written since the engine's start was readable, with the engine's module neither. No import reported an error. An older state of the pool can bring them back, read-only, **but only if that ZFS wrote for a very short time:**

| That ZFS wrote, at 1 MiB/s | Readable again |
|---|---|
| nothing | all 8,192 (four runs) |
| 20 to 23 s | all in two runs, 7,874 in a third, the others gave read errors |
| 83 and 88 s | import refused in one run, all 8,192 in the other |
| 135 s and longer | import refused (three runs) |

1. **Stop all writing to the pool, and do not import it again with that ZFS.** Turn off the import at boot. Then reset the machine rather than export: a disk with 4 KiB sectors keeps 32 states *(read)*, an export used up about 13 of them, a simulated power cut none. Before the reset, save the last writes of other pools with `sync -f MOUNTPOINT`.
2. Load the module of 13 November: `/sys/module/zfs/parameters/zfs_pr19262_status` must exist.
3. Find the state, on a data disk of the pool (`DISK` is its partition, for example `/dev/sda1`):

   ```
   zdb -lu DISK | awk '/txg =/ {t = $3} /timestamp =/ {print t, $0}' | sort -n -u
   ```

   `TXG` is the first number in the last line whose time is **before** the import by the other ZFS.
4. `zpool import -o readonly=on -T TXG POOL`, and copy off. It reads the whole pool first, which can take hours on a large one *(read)*.

- One state too new, and the import reported no error, but no block was readable (two runs). Then `zpool export POOL` and take the line above *(read)*.
- "one or more devices is currently unavailable", although all disks are there: what the state needs has been overwritten. Keep the disks.
- **Never without `readonly=on`.** With `-T` the module refused that (three tries), but `zpool import -F` opened the pool for writing, with the engine off and no block readable (one run).

Only run on a pool with a special mirror.

## Conversion

- It can [crash](#crash) the machine, or stop for lack of space *(later tree)*.
- **It can hang for good on a pool with blocks stored in pieces ("gang blocks")** *(13 November: read; later trees: run)*. Check first: `zpool get -H -o value feature@dynamic_gang_header POOL`. If it says `active`, do not give the command. A nearly full pool can become `active` during the conversion. After the kernel fault: restart, import, do not give the command again; all files were right *(later tree, one run)*.
- Trust `certified=`, not `state=converted`: above about 32 GiB a conversion ends early *(read)*.
- `certified=` comes too early if a returned disk is not yet repaired: a RAIDZ1 of three made RAIDZ2 could not be opened while the other two were away; with one back everything was there (one run). Count on the old parity; keep all disks.
- **Scrub only with `legacy=0` in the status.** A conversion that ended early or was interrupted leaves old data, and a [scrub](#scrub) can then suspend the pool: no scrub, but go on as in [point 2](#known-faults-of-the-engine-in-the-13-november-snapshot) *(read)*.
- **Scrubbed right after an import with a returned disk?** On RAIDZ (stock too) that scrub repairs nothing and reports 0 errors; `certified=` then promises too much: with parity 3 and three disks gone the import failed. Scrub a second time, then repeat the convert command. Better: scrub only once `zpool status` says "resilvered" with a newer date.
- **Write errors on a disk during a resilver?** Remove their cause and scrub twice, as the first scrub can miss converted blocks; then repeat the convert command *(read)*.
- **Before a scrub that `certified=` is to rest on, mount every dataset,** loading its key if it has one; a volume with `volmode=none` needs its device to appear once. A scrub does not see everything that only an unplayed log holds *(read)*. The order is mount, scrub, convert command: repeating the command alone repairs nothing.
- **Never to less parity** *(later tree)*. With a disk missing, `certified=` stays too high. A power cut can make the pool unopenable, data intact (5 of 15 images, slow disks): keep the disks.

## Last writes

A read-only import does not show the synchronous writes of the last seconds before a crash; nor does stock. New data is missing, and overwritten places still show their older contents, without an error (30 of 103,244 in one run, *later tree*). A normal import of full copies of all disks, each on a disk with at least as many bytes, shows them; disconnect the originals, use a spare machine. After a "stack guard page" crash this import needs the [patched module](#patch). A clean `zpool export` avoids this. The newest acknowledged writes [can be lost](#failing-disk).

**If a program writes to a file with `O_DIRECT` and syncs**, as some databases do, a power cut can lose the newest acknowledged synchronous writes of that file system for good, without a message; other programs that sync in the same file system lose theirs too. In one run three of four emulated power cuts lost some: 18 of 1,042 direct writes and 5 of 586 others. Volumes and other file systems lost none. Until you have a repaired module:

```
zfs set direct=disabled POOL
zpool sync POOL
```

With this setting eight power cuts lost nothing (two runs). A file system with its own value needs it too; `zfs get -r -s local direct POOL` lists them *(read)*. Not if a [smaller disk](#smaller-disk) was put in: change no property there.

## Large pools

*(read)* Every block written, read, deleted, scrubbed or converted gets a record. Above 67,108,863 records every import without the patch crashes, read-only too: 1 TiB of 16 KiB blocks, 512 GiB of 8 KiB.

Do not scrub. Copy off in time, by a read-only import. Its reads make records, in memory only: 19 GB for 1 TiB of 16 KiB blocks. If memory runs out, restart, import read-only again, copy the rest.

## Patch

**Patch for the 13 November tree, commit `14fce62`**

It repairs the crash in the cleanup pass (conversion, normal import) and failing imports above about 65,000 ranges (one run at about 75,000) and, by our reading, above 67,108,863 records.

Not repaired (read from the source):
- A start above about 245,000 ranges suspends the pool.
- A nearly full pool above about 51,000 ranges, or a start after an interrupted start, can do the same.
- A [scrub, a resilver, fast reading](#scrub) or a [burst](#burst) of writes still suspends a pool whose catalogue is new. Run once with the patch: the import of a pool with a stored scrub, suspended and hung as without it; the rest *(read)*.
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

Tested once each, on emulated disks, RAIDZ1 of six, Linux 6.8, up to about 30,000 ranges, the import also at about 75,000: a conversion to its end, the import of a crashed pool, a crashed conversion finished. We read the data with two disks missing for one pair only.

The patch lies in this directory, `er26-er29-13nov.patch`.
