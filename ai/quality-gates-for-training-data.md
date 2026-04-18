# Training data needs quality gates, not just volume

More data isn't better if the quality is unchecked. Before feeding data into model training:

1. **Dedup** — duplicate records bias the model toward overrepresented patterns
2. **Null/missing audit** — know your completeness rate per field
3. **Label accuracy** — if humans annotated it, measure inter-annotator agreement
4. **Recency** — stale data can teach outdated patterns (especially in fast-moving domains like clinical trials)
5. **Provenance** — can you trace each record to a source? If not, it's not auditable

A 50K-row dataset with quality gates beats a 500K-row dump with no checks.
