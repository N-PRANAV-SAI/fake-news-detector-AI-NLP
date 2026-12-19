# TrustSignal Architecture

```mermaid
flowchart LR
  IN["Article / Claim Text"] --> HASH["SHA-256 content_hash Dedup"]
  HASH --> ML["TF-IDF + Logistic Regression"]
  ML --> RS["Composite Risk Score (50% ML / 30% Evidence / 20% Source)"]
  RS --> BAND["LIKELY REAL / UNCERTAIN / LIKELY FAKE"]
  BAND --> DB["SQLite/PostgreSQL Audit Log & Confounding Diagnostics"]
```
