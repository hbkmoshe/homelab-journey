# Phase 2: Backups (in progress)

**Goal:** every guest backed up nightly, restores proven, then 3-2-1 (a second copy off the backup host).

## What is in place
- **Proxmox Backup Server** runs as a container on the backup hypervisor, with one datastore.
- **One cluster-wide backup job**, nightly in snapshot mode, covers every guest not tagged `template` or `nobackup`. New services built from the golden template are covered automatically.
- **Prune and verify jobs.** Retention is 7 daily, 4 weekly and 6 monthly.
- **Restore tested:** a container was restored to a different host under a new ID, checked, and removed.

## Incident: the datastore filled up
- **Symptom:** a nightly job ended with errors. The datastore showed 0 bytes free.
- **Cause:** the datastore sat on the PBS container's own root disk, sized at 100 GB. After deduplication, about 266 GB of logical backups took about 51 GB on disk. But about 40 GB of chunks that prune had already released were still waiting for garbage collection. GC removes a chunk only once it has been unreferenced for more than 24 hours, so a full disk and "pending" chunks can coexist.
- **Fix, with no backups deleted:**
  1. Grew the container disk online (+30 GB, thin-provisioned pool with headroom).
  2. Ran garbage collection by hand. It reclaimed about 40 GB, and usage dropped to 44%.
- **Prevention:**
  - Put the datastore on dedicated storage, not the container's root disk. It moves to the NAS later in this phase.
  - Alert on datastore usage above 80%.
  - Size for retention × change rate, not just today's on-disk size.

## Still to do
- Move the datastore to the NAS (dedicated share), then add a second, off-site copy (sync job or cloud target).
- Monthly restore test, recorded as a change.
