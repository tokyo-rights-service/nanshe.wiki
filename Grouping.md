# Grouping

Select keys under **Group by** in the order you want them to appear. The numbers beside selected columns show that order. To change the order, clear the selection and choose the columns again.

- **One row per combination** — Select both store and product, then add Sum for units.
- **One row per store** — Select store alone. Add Distinct count for product to see how many different products each store sold.
- **Grand total** — Clear all keys and keep one or more metrics. An input with only headers produces only output headers.
- **Unique rows** — Select all columns as keys and remove the metrics with ×. Select fewer keys to keep just their unique combinations.

Keys use exact text. Case, spaces, empty strings and leading zeros matter. The values `01` and `1` identify different groups. Results are ordered lexicographically by the selected keys, so `10` precedes `2`. The First and Last operations still follow input order within each group.

## Combine calculations

Use **+ Add** for each calculation. For example, calculate Sum, Mean and Maximum on revenue. The suggested names are based on the input column and operation. Enter your own names to avoid collisions or clarify what the figures mean. Changing a key, calculation, name or output format discards the previous preview. Run **Aggregate** again.

See [[Metrics|Metrics]] for empty fields, precision and text comparisons.
