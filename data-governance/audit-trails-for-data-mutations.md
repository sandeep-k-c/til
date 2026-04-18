# Every data mutation needs an audit trail

In regulated data environments, every change to a record should create an immutable audit entry — not overwrite the previous state.

A good audit row captures:
- **Who** made the change (user or system)
- **What** changed (table, column, old value, new value)
- **When** (timestamp)
- **Why** (mandatory reason/justification)

Rollbacks should also be audited — they create *new* audit rows, not delete old ones. The full history is always preserved.

This matters for compliance, reproducibility, and trust in downstream analytics or AI training pipelines that consume this data.
