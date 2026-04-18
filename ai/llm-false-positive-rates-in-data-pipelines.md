# LLM-based data pipelines need false positive monitoring

When using LLMs to classify, extract, or merge data at scale, even a small error rate compounds fast.

Example: an entity-matching pipeline with 95% accuracy sounds great — but at 100K records, that's 5,000 incorrect merges. In regulated or scientific contexts, that's unacceptable.

Mitigations:
- **Sample-based human review** on every batch
- **Confidence thresholds** — only auto-accept high-confidence matches, queue the rest for review
- **Rollback capability** — every automated change should be reversible
- **Trend monitoring** — track error rates over time, not just per-batch

Automation is the goal, but auditability is the constraint.
