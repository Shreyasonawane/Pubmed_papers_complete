# PubMed Pharma Paper Fetcher

A Python CLI tool to fetch PubMed papers with non-academic (pharma/biotech) author affiliations.

## Features
- Full PubMed query support
- Filters papers by author affiliations
- Outputs to CSV or console

## Installation
```bash
poetry install
```

## Usage
```bash
poetry run get-papers-list "cancer immunotherapy" -f results.csv --debug
```

## External Tools
- [PubMed API](https://www.ncbi.nlm.nih.gov/home/develop/api/)
- Built using: `requests`, `click`, `lxml`
