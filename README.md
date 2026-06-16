# cofiswarm-pgvector

Cofiswarm component: `pgvector`.

- Layout: [REPO-STANDARD-LAYOUT](https://github.com/keepdevops/cofiswarmdev/blob/main/docs/REPO-STANDARD-LAYOUT.md)
- Migration: [MIGRATION-SPRINTS](https://github.com/keepdevops/cofiswarmdev/blob/main/docs/MIGRATION-SPRINTS.md)

## FHS paths

| Path | Purpose |
|------|---------|
| `/etc/cofiswarm/pgvector/` | config |
| `/var/lib/cofiswarm/pgvector/` | state |
| `/var/log/cofiswarm/pgvector/` | logs |

## Test

```bash
./test/scripts/assert-layout.sh pgvector
```
