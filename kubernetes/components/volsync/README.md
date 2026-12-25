All Volsync substitutions:

APP: (required) name of the pvc for which this will be named
VOLSYNC_ACCESSMODES: (default=ReadWriteOnce)
VOLSYNC_CAPACITY: (default=5Gi)
VOLSYNC_STORAGECLASS: (default=longhorn-fast)

VOLSYNC_CACHE_ACCESSMODES: (default=ReadWriteOnce)
VOLSYNC_CACHE_CAPACITY: (default=10Gi) all Apps share one kopia repo, so the (unbounded) index cache scales with the whole repo, not the App. The two limits below do not cover it — leave headroom.
VOLSYNC_CACHE_STORAGECLASS: (default=longhorn-ultra-fast)
VOLSYNC_CACHE_METADATA_MB: (default=2560) kopia metadata cache limit, ~25% of a 10Gi cache
VOLSYNC_CACHE_CONTENT_MB: (default=768) kopia content cache limit, ~7% of a 10Gi cache

VOLSYNC_PUID: (default=4012)
VOLSYNC_PGID: (default=4014)

VOLSYNC_SNAPSHOTCLASS: (default=longhorn)

VOLSYNC_SCHEDULE: (default='40 3/4 * * *') Every 4 hours. Always set it: see the schedule slots below.
VOLSYNC_SNAP_ACCESSMODES: (default=ReadWriteOnce)
VOLSYNC_CACHE_ACCESSMODES: (default=ReadWriteOnce)
VOLSYNC_HOURLY: (default=24) Newest snapshots to keep, at most one per hour: 4 days at 4-hourly, 12 days at 12-hourly
VOLSYNC_DAILY: (default=7) Dailies for one week

## Schedule slots (UTC)

Every sync makes Longhorn copy the whole volume (to 2 replicas) before the mover pod starts, so the mover jitter does not spread that load. Give each App its own `VOLSYNC_SCHEDULE` minute, and avoid `:00`, which overlaps the CNPG backups and kopia maintenance.

| Slot | Use |
| --- | --- |
| `:10`-`:30`, every 4 hours | small Apps, 5 minutes apart, spread over the hour offsets `0/4`, `1/4` and `2/4` |
| `30 3/4` | palworld |
| `:43`-`:46` | keep free: volsync-cleanup runs at `:45`, and tuppr needs a moment with no sync running |
| `:47`, every 12 or 24 hours | large Apps, never two in the same hour |

Pick the cadence by size: each sync writes about twice the volume's used space.

`grep -rn VOLSYNC_SCHEDULE kubernetes/apps` lists the slots in use.
