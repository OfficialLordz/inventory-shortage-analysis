# Inventory Shortage Analysis

I investigated inventory discrepancies in synthetic training data using Python in Jupyter Notebook. The question was not simply whether stock was short. I needed to separate repeated count observations, timing problems and unmatched records from discrepancies that genuinely warranted investigation.

## Data

The five CSV files in `data/source/` are synthetic and fictional. They cover opening stock, physical counts, inventory movements, adjustments and unit conversions. They do not describe a real company, product, person, inventory event, shortage or loss.

Field definitions are in `docs/data_dictionary.md`. Source-file hashes are in `docs/source_sha256.sha256`.

## Method

The notebook checks record linkage and data quality first, converts quantities to each product's base unit, then builds expected-stock snapshots under different transaction-time interpretations. I compared effective time with posting time because late or backdated records can change which count interval a movement belongs to.

Positive-only shortage, signed net variance and overages are kept separate throughout. That matters because overages can offset shortages in a signed total, while positive-only shortage can repeat the same discrepancy across count intervals. Neither measure should be read on its own as unique cumulative loss.

For products with enough complete intervals, the notebook reports mean signed net variance and conditional 95% Student t intervals. Those intervals are exploratory: five or six monthly intervals are too few to verify independence, stability or normality reliably. SKU-006 has only two usable count rows and no complete interval, so I did not estimate a product-level discrepancy for it.

## Outputs

- `outputs/findings_note.md` — findings, uncertainty, limitations and next actions
- `outputs/product_assessment.csv` — one assessment row for each of the eight products, with traceability IDs

SKU-003 and SKU-008 are classified as discrepancies warranting investigation. That is a reason to recount and inspect source records, not proof of theft or loss.

## Run it

From the project root:

```bash
python -m pip install -r requirements.txt
jupyter notebook notebooks/inventory_shortage_phase1.ipynb
```

Run all cells from the beginning. The notebook resolves paths from the project root, verifies the five source hashes, and regenerates both files in `outputs/`.
