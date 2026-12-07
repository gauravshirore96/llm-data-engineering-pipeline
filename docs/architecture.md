# System Architecture

## 1. Architecture Overview

The LLM Data Engineering Pipeline follows Medallion Architecture to transform unstructured web documents into model-specific training datasets.

```mermaid
flowchart TD
    A[Common Crawl - WARC Files] --> B[Bronze Landing - UC Volume]
    B --> C[WARC Parser]
    C --> D[Bronze Raw - Delta Table]
    B --> M[Ingestion Audit]
    D --> E[HTML Extraction]
    E --> F[Text Normalization]
    F --> G[Language Detection]
    G --> H[PII Masking]
    H --> I[Quality Validation]
    I --> J[Exact Deduplication]
    J --> K[Near-Duplicate Detection]
    K --> L[Silver Cleaned Documents]
    I --> R[Silver Rejected Documents]
    J --> R
    K --> R
    L --> T[LLM Tokenization]
    T --> S[Sequence Preparation]
    S --> P[Padding and Attention Masks]
    P --> V[Training and Validation Split]
    V --> W[Gold Training Dataset]
    W -.-> X[LLM Fine-Tuning - Planned]
    L -.-> Y[RAG Pipeline - Planned]
```

## 2. Data Flow

| Source | Destination | Processing |
|---|---|---|
| Common Crawl | Bronze Landing | File ingestion |
| Bronze Landing | Bronze Raw | WARC parsing and metadata extraction |
| Bronze Raw | Silver | Text cleaning, validation and deduplication |
| Silver | Gold | Tokenization and training sequence preparation |
| Gold | LLM | Model fine-tuning — planned |
| Silver | RAG | Chunking and embeddings — planned |

## 3. Data Storage

| Layer | Storage object |
|---|---|
| Landing | Unity Catalog Volume |
| Raw | Delta table |
| Silver Cleaned | Delta table |
| Silver Rejected | Delta table |
| Gold | Delta table |
| Monitoring | Delta audit table |

## 4. Reliability and Fault Tolerance

- Temporary files prevent incomplete downloads from being treated as completed files.
- Existing-file checks prevent repeated file ingestion.
- SHA-256 checksums provide file and document fingerprints.
- Insert-only Delta MERGE prevents duplicate record insertion during sequential reruns.
- Bronze processing status is updated only after successful Silver persistence and reconciliation.
- Rejected records are stored separately with rejection reasons.
- Original WARC files are retained for auditing and reprocessing.

## 5. Data Quality and Privacy

- HTTP response validation
- English-language filtering
- Character and word count validation
- Alphabetic and unique word ratio checks
- PII detection and masking using Microsoft Presidio
- Exact deduplication using SHA-256
- Near-duplicate detection using trigram shingles and Jaccard similarity

## 6. Training Dataset Design

The Gold layer generates the following training attributes:

- Input IDs
- Attention masks
- Training labels
- Sequence identifiers
- Document identifiers
- Training and validation assignments
- Tokenizer metadata

Documents are split at the document level to reduce data leakage between training and validation datasets.

## 7. Current Design Limitations

- Single-file ingestion using a small Common Crawl sample.
- Driver-side WARC parsing and duplicate resolution.
- Quadratic comparison complexity for direct Jaccard similarity.
- Batch-level rather than historical deduplication.
- Separate Delta transactions across Bronze and Silver tables.
- Fixed-length training sequence padding.
- Unpinned dependency and tokenizer versions.
- PII masking is not a guarantee of complete anonymization.

## 8. Future Architecture Improvements

- Distributed WARC ingestion
- Historical document deduplication
- Scalable MinHash LSH implementation
- Dataset versioning
- Pipeline execution audit framework
- Databricks Workflows
- LLM fine-tuning
- RAG and vector search integration
- Automated testing
- CI/CD using GitHub Actions and Databricks deployment tooling