# LLM Data Engineering Pipeline

An end-to-end AI Data Engineering project designed to transform unstructured web data into high-quality, training-ready datasets for Large Language Models (LLMs), with planned support for Retrieval-Augmented Generation (RAG).

The project implements Medallion Architecture using Azure Databricks, PySpark, Delta Lake and Unity Catalog.

## Project Objectives

- Build an end-to-end data pipeline for unstructured web data.
- Implement scalable data cleaning and transformation techniques.
- Detect and mask personally identifiable information (PII).
- Implement document quality validation.
- Identify exact and near-duplicate documents.
- Generate model-specific tokens and training sequences.
- Prepare datasets for LLM training and RAG applications.

## Architecture

```mermaid
flowchart TD
    A[Common Crawl] --> B[Bronze Landing]
    B --> C[Bronze Raw]
    C --> D[Silver Processing]
    D --> E[Cleaned Documents]
    D --> F[Rejected Documents]
    E --> G[Gold LLM Training Dataset]
    E -.-> H[Gold RAG Dataset - Planned]
    G -.-> I[LLM Fine-Tuning - Planned]
    H -.-> J[Vector Database - Planned]
    J -.-> K[RAG Application - Planned]
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Azure Databricks | Data processing platform |
| PySpark | Distributed data transformations |
| Python | Ingestion and text processing |
| Delta Lake | Data storage and ACID transactions |
| Unity Catalog | Data governance and organization |
| Common Crawl | Raw web data source |
| Warcio | WARC file parsing |
| Trafilatura | HTML text extraction |
| Langdetect | Language identification |
| Microsoft Presidio | PII detection and masking |
| spaCy | Natural language processing |
| SHA-256 | Exact document deduplication |
| Jaccard Similarity | Near-duplicate detection |
| Hugging Face Transformers | LLM tokenization |
| DistilGPT2 | Target language model |
| GitHub | Source code version control |

## Medallion Architecture

### Bronze Landing

- Download original Common Crawl WARC files.
- Preserve source files in Unity Catalog Volumes.
- Implement chunk-based file downloading.
- Generate SHA-256 file checksums.
- Prevent duplicate file ingestion.
- Maintain ingestion audit logs.
- Handle download failures using temporary files.

### Bronze Raw

- Parse WARC files using Warcio.
- Extract HTML responses and source metadata.
- Capture URLs, HTTP status codes and crawl timestamps.
- Generate batch-level processing metadata.
- Implement record-level idempotency using Delta MERGE.
- Track downstream processing status.

### Silver Layer

The Silver layer transforms raw HTML into cleaned and validated documents.

#### Text Processing

- HTML content extraction
- Boilerplate removal
- Unicode normalization
- Whitespace normalization
- Language detection
- PII detection and masking

#### Data Quality Validation

| Quality Metric | Initial Threshold |
|---|---|
| HTTP status | 200 |
| Language | English |
| Minimum characters | 200 |
| Minimum words | 50 |
| Alphabetic ratio | 60% |
| Unique word ratio | 30% |

Rejected documents are stored separately with rejection reasons for auditing.

#### Document Deduplication

**Exact deduplication**

- SHA-256 content hashing
- PySpark window functions
- Deterministic document selection

**Near-duplicate detection**

- Word tokenization
- Trigram shingling
- Jaccard similarity
- Similarity threshold greater than 80%
- Greedy duplicate resolution

MinHash LSH was also explored. Direct Jaccard similarity is currently used due to a Spark Connect compatibility issue encountered with the MLlib similarity join.

### Gold Layer — LLM Training Dataset

- Model-specific tokenization using Hugging Face.
- End-of-sequence token generation.
- Document splitting into training sequences.
- Fixed-length sequence padding.
- Attention mask generation.
- Training label generation.
- Deterministic document-level training and validation splitting.
- Unique sequence identifiers.
- Training dataset persistence using Delta Lake.

#### Training Configuration

| Parameter | Value |
|---|---|
| Model | distilbert/distilgpt2 |
| Sequence length | 512 tokens |
| Target training split | 80% |
| Target validation split | 20% |
| Training objective | Causal Language Modeling |
| Padding label | -100 |

## Repository Structure

```text
llm-data-engineering-pipeline/
├── notebooks/
│   ├── 01_explore_common_crawl
│   ├── 02_setup_lakehouse
│   ├── 03_bronze_landing_ingestion
│   ├── 04_bronze_raw_processing
│   ├── 05_silver_text_extraction
│   └── 06_gold_llm_training_dataset
├── docs/
├── requirements.txt
├── .gitignore
└── README.md
```

## Unity Catalog Structure

```text
llm_lakehouse/
├── bronze/
│   ├── common_crawl_landing (Volume)
│   └── web_documents_raw
├── silver/
│   ├── web_documents_cleaned
│   └── web_documents_rejected
├── gold/
│   └── llm_training_dataset
└── monitoring/
    └── ingestion_audit
```

## Execution Instructions

1. Configure an Azure Databricks workspace with Unity Catalog.
2. Clone this repository into a Databricks Git folder.
3. Install the required Python libraries.
4. Execute the source exploration notebook.
5. Execute the Lakehouse setup notebook.
6. Execute the Bronze Landing ingestion notebook.
7. Execute the Bronze Raw processing notebook.
8. Execute the Silver transformation notebook.
9. Execute the Gold training dataset notebook.
10. Validate the generated Delta tables.

## Engineering Concepts Implemented

- Medallion Architecture
- ETL pipelines
- Unstructured data processing
- Schema enforcement
- Record-level idempotency
- Delta MERGE
- Incremental Bronze-to-Silver processing
- Batch tracking
- Data quality validation
- Data reconciliation
- Exception handling
- Audit logging
- Document deduplication
- Data leakage prevention through document-level splitting
- LLM training data preparation

## Project Status

- [x] Common Crawl source exploration
- [x] Unity Catalog configuration
- [x] Bronze Landing ingestion
- [x] Bronze Raw processing
- [x] Silver text extraction
- [x] Text normalization
- [x] Language detection
- [x] PII masking
- [x] Document quality validation
- [x] Exact deduplication
- [x] Near-duplicate detection
- [x] Silver Delta table persistence
- [x] LLM tokenization
- [x] Gold training dataset preparation
- [ ] Hugging Face dataset export
- [ ] LLM fine-tuning
- [ ] RAG text chunking
- [ ] Embedding generation
- [ ] Vector database integration
- [ ] RAG application
- [ ] Historical deduplication
- [ ] Databricks Workflows
- [ ] CI/CD deployment

## Current Limitations

- The pipeline currently processes a small Common Crawl sample.
- WARC parsing currently uses driver-side processing.
- Direct Jaccard similarity has quadratic comparison complexity.
- Document deduplication is currently limited to individual batches.
- PII detection cannot guarantee complete removal of personal information.
- Gold dataset generation currently uses a full refresh.
- Production-scale performance has not yet been benchmarked.
- Source content usage rights must be verified before actual model training.

## Data Source

Common Crawl: https://commoncrawl.org/

## Author

**Gaurav Shirore**

Data Engineer | Azure Databricks | PySpark | SQL | Delta Lake | AI Data Engineering