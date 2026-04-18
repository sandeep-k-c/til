# Data lineage is critical for AI training data

When data feeds into AI model training, you need to trace every record back to its origin:

- **Source:** Where did this data come from? (API, manual entry, scrape, partner feed)
- **Transformations:** What cleaning, normalization, or enrichment was applied?
- **Freshness:** When was it last validated or refreshed?
- **Quality flags:** Was it human-reviewed, auto-validated, or raw?

Without lineage, you can't audit model behavior, debug bad outputs, or satisfy regulatory questions about what the model was trained on. Garbage lineage = garbage trust.
