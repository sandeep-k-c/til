# Validate enums and controlled vocabularies at ingestion, not downstream

If your data model uses enums (drug status, trial phase, disease classification), validate incoming values against the allowed set *before* they hit the database.

Bad pattern: accept free text, clean it later in ETL.
Good pattern: reject or flag invalid values at the API/ingestion layer with a clear error.

This prevents dirty data from propagating into analytics, reports, or training datasets where it's much harder to catch and fix.
