# SLR-Automate

An open-source Python pipeline that supports selected stages of systematic literature reviews. SLR-Automate builds source-adapted search queries from structured concepts, retrieves bibliographic records from scholarly APIs, deduplicates records across sources, applies configurable title- and abstract-based keyword screening, and produces bibliographic files, run metadata, and an automated screening-flow diagram.

## Features

- Six scholarly API connectors: OpenAlex, Crossref, DOAJ, Europe PMC, Semantic Scholar, and arXiv.
- Structured query builder for research concepts and synonyms, with source-specific query adaptation.
- Configurable publication-year range and maximum number of records retrieved per source.
- Cross-source deduplication using DOI and normalized-title matching.
- Configurable preliminary screening based on title and available abstract.
- Automated identification and preliminary-screening flow diagram (not a full PRISMA 2020 review flow).
- BibTeX export, CSV files, and an Excel workbook.
- Timestamped run folders containing the configuration and run summary.
- Streamlit GUI with Pipeline, Dashboard, and Results tabs.

Retrieval is subject to per-source limits, API availability, rate limits, and changes in the providers' indexes. Results should not be interpreted as exhaustive coverage, and repeating a search may not return identical records.

## Installation

Python 3.10 or newer is required.

    git clone https://github.com/owaiscs9985/slr-automate.git
    cd slr-automate
    python -m venv .venv
    # Windows:
    .venv\Scripts\activate
    # macOS/Linux:
    source .venv/bin/activate
    pip install .

To install the optional graphical-interface dependencies:

    pip install ".[gui]"

The core dependencies and optional dependency groups are declared in `pyproject.toml`.

## Quick start — Command line

A sample configuration is provided in `examples/example_query.yaml`. Run it after installing the package:

    slr-automate examples/example_query.yaml

The configuration can define concepts and synonyms, a publication-year range, sources, a per-source retrieval cap, screening keywords, and the minimum number of inclusion-keyword matches.

Each run creates a timestamped folder under the configured output directory. Typical outputs include:

    results_all.csv              Deduplicated records before screening
    results_included.csv         Records retained after screening
    results_included_full.csv    Retained records with full abstracts
    results_included.xlsx        Excel workbook
    results_included.bib         BibTeX file
    prisma_flow.png              Automated identification and preliminary-screening flow
    query_metadata.txt           Run summary and retrieval counts
    config_used.yaml             Configuration used for the run

## Quick start — Streamlit GUI

Install the GUI dependencies, then run:

    streamlit run app.py

The GUI provides three tabs:

- Pipeline — configure concepts, sources, year range, and screening rules.
- Dashboard — descriptive visualizations of the retrieved and deduplicated corpus.
- Results — inspect retained records and access generated downloads.

## Data sources

SLR-Automate provides connectors for OpenAlex, Crossref, DOAJ, Europe PMC, Semantic Scholar, and arXiv. API-key requirements, availability, rate limits, and returned fields are determined by the respective services and may change. Semantic Scholar may require an API key or return rate-limited responses. arXiv applies service usage limits. Consult each provider's current API documentation when planning large retrievals.

## Testing

Run the project's functional validation script:

    python tests/functional_validation.py

Additional test and benchmark scripts are available in the `tests/` directory. Their results should be interpreted according to the checks implemented in each script; functional checks do not establish screening accuracy against a manually assessed reference dataset.

## Citation

If you use SLR-Automate in your research, please cite the software version you used. Machine-readable citation metadata is provided in `CITATION.cff`.

## License

MIT — see [LICENSE](LICENSE) for details.

## Contact

Owais Khan — owaiscs@gmail.com
