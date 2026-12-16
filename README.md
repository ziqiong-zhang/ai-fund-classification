# Identifying funds that use AI in investment decisions

Python data pipeline from my master's thesis. It pre-filters SEC fund prospectuses by keyword, classifies them with the OpenAI API, and matches them to N-CEN fund data by ID and date.

## Data

The data is public and not included here. Unzip it into one folder per period, next to the notebook:

- `Investment Prospectus/`: [Mutual Fund Prospectus Risk/Return Summary Data Sets](https://www.sec.gov/data-research/sec-markets-data/mutual-fund-prospectus-riskreturn-summary-data-sets)
- `N-CEN/`: [Form N-CEN Data Sets](https://www.sec.gov/data-research/sec-markets-data/form-n-cen-data-sets)

## Requirements

`pandas`, `openpyxl`, `openai`, and an OpenAI API key in the `OPENAI_API_KEY` environment variable.

## Known limitation

The keyword filter is broad on purpose (`ML` also matches `MLP`). The LLM step is meant to remove such false positives.
