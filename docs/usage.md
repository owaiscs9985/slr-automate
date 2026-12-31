# SLR-Automate User Guide

This guide covers configuration, source behavior, screening, and outputs for SLR-Automate.

## Configuration reference

SLR-Automate reads a YAML configuration file. A configuration must provide either a raw `query` or structured `concepts`.

### Query input

Structured concepts (recommended):

    concepts:
      concept name:
        - synonym 1
        - synonym 2
      another concept:
        - synonym

The pipeline constructs a canonical Boolean query by joining synonyms within each concept with OR and joining concepts with AND.

Raw query string:

    query: '"reinforcement learning" AND "wireless sensor network"'

### Filtering

| Field | Type | Default | Purpose |
|---|---|---:|---|
| `from_year` | int | none | Lower publication-year bound |
| `to_year` | int | none | Upper publication-year bound |
| `max_per_source` | int | 100 | Maximum records retrieved from each source |
| `sources` | list | all configured sources | Sources to query |

The per-source maximum is a retrieval cap, not a guarantee that the source will return that many records. Actual counts depend on query matching, provider limits, API availability, and rate limiting.

### Screening

| Field | Type | Default | Purpose |
|---|---|---:|---|
| `include_keywords` | list | [] | Inclusion terms to match |
| `exclude_keywords` | list | [] | Terms that cause exclusion |
| `min_include_matches` | int | 1 | Minimum number of distinct inclusion terms that must match |

### Output

| Field | Type | Default | Purpose |
|---|---|---:|---|
| `output_dir` | str | output | Parent folder for outputs |
| `use_timestamp` | bool | true | Create a timestamped subfolder per run |
| `abstract_max_chars` | int | 300 | Abstract length in the truncated output |

## Query builder and source adaptation

The canonical Boolean expression is adapted to the query syntax accepted by each provider. In the current implementation:

| Source | Query form |
|---|---|
| OpenAlex | Canonical Boolean query |
| Crossref | Plain keyword string |
| DOAJ | Canonical Boolean query |
| Europe PMC | Canonical Boolean query |
| Semantic Scholar | Plain keyword string |
| arXiv | Canonical Boolean query, with date filtering where configured |

Year filtering is passed using the date-filter parameters supported by each connector. Provider-side interpretation and indexing behavior can differ; inspect the saved run metadata and provider documentation when interpreting results.

## Sources, limits, and availability

Each connector has a configurable maximum number of records to retrieve per source. Pagination and rate limits are handled by the individual connectors. A provider may return fewer records than the configured cap, return no records, or be skipped when access is unavailable or retry attempts are exhausted. Semantic Scholar may rate-limit unauthenticated requests, and arXiv applies request-rate restrictions.

Consequently, a run is bounded by its configured retrieval cap and by the behavior of external services. The same configuration does not guarantee identical results on later dates because provider indexes, metadata, APIs, and rate limits can change.

## Screening rules

Screening uses each record's title and available abstract:

1. The title and abstract are combined and converted to lowercase.
2. Exclusion keywords are checked first. A record matching any exclusion keyword is excluded.
3. If no inclusion keywords are configured, a record not excluded by the previous step is retained.
4. Otherwise, the number of distinct inclusion keywords found is counted. The record is retained when the count is at least `min_include_matches`.

Each inclusion keyword contributes at most one match. Matching uses substring searches, not word-boundary matching. If an abstract is missing, screening uses the title alone. This is a preliminary automated screening step; it does not replace manual assessment or full-text eligibility review.

## Deduplication

Records are deduplicated using DOI matching followed by normalized-title matching. DOI values are trimmed and lowercased before exact comparison. Titles are lowercased, punctuation is removed, and repeated whitespace is collapsed before exact comparison. This is not fuzzy matching. When a duplicate is found, the first encountered record is retained and missing metadata fields may be filled from the subsequent record.

## Output artifacts

| File | Contents |
|---|---|
| `results_all.csv` | Deduplicated records before screening |
| `results_included.csv` | Records retained after screening, with truncated abstracts |
| `results_included_full.csv` | Retained records with full abstracts |
| `results_included.xlsx` | Excel workbook |
| `results_included.bib` | Standalone BibTeX file |
| `prisma_flow.png` | Automated identification and preliminary-screening flow |
| `query_metadata.txt` | Human-readable run summary and source counts |
| `config_used.yaml` | Configuration used for the run |

The screening-flow diagram reports the stages performed by the software. It does not represent full-text eligibility assessment or final study inclusion.

## Reproducibility and traceability

Each run is written to a unique timestamped folder. The configuration is copied to `config_used.yaml`, and `query_metadata.txt` records the canonical query and retrieval and processing counts. These files document the configuration and processing steps used in a run.

To rerun a prior configuration, pass its saved YAML file to the command-line interface:

    slr-automate output/<run-folder>/config_used.yaml

Rerunning a configuration does not guarantee identical retrieval results because external APIs and their indexed records can change. For stronger reproducibility, preserve the original retrieved-record files and run metadata alongside the configuration.

## Troubleshooting

**PermissionError when writing Excel:** Close the workbook in Excel, or use timestamped output folders.

**Semantic Scholar returns few or no results:** Unauthenticated access may be rate-limited. Check the provider's current API guidance and the run log.

**arXiv returns no results:** Check the query syntax, date range, and provider rate limits.

**A source returns no output:** The provider may be temporarily unavailable, the query may not match indexed records, or a rate limit may have been reached. Check `query_metadata.txt` and the terminal log.
