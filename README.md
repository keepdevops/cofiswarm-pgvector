# cofiswarm-pgvector

Cofiswarm component: `pgvector`.

- Layout: [REPO-STANDARD-LAYOUT](https://github.com/keepdevops/cofiswarm-docs/blob/main/REPO-STANDARD-LAYOUT.md)
- Migration: [MIGRATION-SPRINTS](https://github.com/keepdevops/cofiswarm-docs/blob/main/MIGRATION-SPRINTS.md)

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
