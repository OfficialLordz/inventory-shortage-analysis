# Inventory dataset data dictionary

## Scope and handling

This dictionary describes the supplied synthetic CSV inputs. The files cover eight product IDs, three locations (`WH-CENTRAL`, `STORE-NORTH`, `STORE-SOUTH`), and six monthly count intervals from January through June 2026. All populated timestamps are UTC ISO 8601 strings. Parse timestamp columns explicitly when loading them; CSV does not store data types.

Blank fields represent missing information, not zero. In `physical_counts.csv`, use `count_status` to distinguish observed and missing counts. Preserve source files unchanged and create cleaned or derived data separately.

## Source files

### `physical_counts.csv`

144 rows; one row per product, location, and scheduled interval.

| Column | Meaning | Expected type |
|---|---|---|
| `count_id` | Unique count-record identifier | string |
| `count_interval_id` | Scheduled interval identifier | string |
| `counted_at` | Physical count timestamp | UTC datetime |
| `product_id` | Product identifier | string |
| `location_id` | Location identifier | string |
| `count_qty` | Observed quantity in `count_unit`; blank when no usable count | numeric, nullable |
| `count_unit` | Unit used for the count | string |
| `count_status` | `observed` or `missing` | category/string |
| `count_note` | Count-status note | string |

### `inventory_movements.csv`

384 rows. `quantity` is a nonnegative magnitude; direction is given by `movement_type`.

| Column | Meaning | Expected type |
|---|---|---|
| `movement_id` | Unique movement-row identifier | string |
| `transaction_id` | Transaction grouping identifier; shared by transfer legs | string |
| `movement_type` | `receipt`, `issue`, `transfer_out`, or `transfer_in` | category/string |
| `product_id` | Product identifier | string |
| `location_id` | Location affected by this row | string |
| `from_location_id` | Transfer origin; blank for non-transfer rows | nullable string |
| `to_location_id` | Transfer destination; blank for non-transfer rows | nullable string |
| `quantity` | Movement magnitude in `unit` | numeric |
| `unit` | Unit used for this movement | string |
| `effective_at` | Time the movement took effect | UTC datetime |
| `posted_at` | Time the movement was recorded | nullable UTC datetime |
| `reference_id` | Supporting record reference | nullable string |

Receipts and transfer-ins increase the named location; issues and transfer-outs reduce it. Reconcile transfer legs by `transaction_id` and account for both locations.

### `adjustments.csv`

Two rows. `quantity` is signed: positive increases stock and negative decreases it.

| Column | Meaning | Expected type |
|---|---|---|
| `adjustment_id` | Unique adjustment identifier | string |
| `product_id` | Product identifier | string |
| `location_id` | Location affected | string |
| `quantity` | Signed adjustment quantity in `unit` | numeric |
| `unit` | Unit used for the adjustment | string |
| `effective_at` | Time the adjustment took effect; may be blank | nullable UTC datetime |
| `posted_at` | Time the adjustment was recorded | UTC datetime |
| `reason_code` | Supplied reason category | string |
| `reason_note` | Supplied explanation | string |
| `reference_id` | Supporting record reference | string |

There are only two adjustments and no supplied reason-code reference. One effective timestamp is missing. Treat the reason-code coverage and timing evidence as limited; do not infer an effective time from posting time alone.

### `opening_stock.csv`

24 rows: one opening balance for each product-location pair.

| Column | Meaning | Expected type |
|---|---|---|
| `opening_id` | Unique opening-record identifier | string |
| `product_id` | Product identifier | string |
| `location_id` | Location identifier | string |
| `quantity` | Opening quantity in `unit` | numeric |
| `unit` | Unit used for the opening balance | string |
| `effective_at` | Opening balance effective timestamp | UTC datetime |

### `unit_conversions.csv`

16 rows: one base-unit and one alternate-unit definition per product.

| Column | Meaning | Expected type |
|---|---|---|
| `product_id` | Product identifier | string |
| `unit` | Source unit | string |
| `base_unit` | Product's common comparison unit | string |
| `to_base_factor` | Multiply source quantity by this factor to convert to the base unit | numeric |

Base-unit rows have factor 1. Use the supplied factors; do not infer conversions.

## Data-quality fields

The source contains 17 count rows marked `missing`, one movement row with missing posting/reference metadata, and one adjustment with a missing effective timestamp. These fields remain as supplied. Their presence does not establish why a discrepancy occurred.

The dataset has six scheduled intervals. Six observations are a limited basis for product-level uncertainty estimates, and count rows within an interval may not be independent. A product with only two usable intervals cannot support a product-level uncertainty estimate. Check actual interval coverage and data quality before estimating uncertainty for any product.
