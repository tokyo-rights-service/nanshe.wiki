# Grouping

In **Columns**, each row shows a column name or number followed by sample values. Select keys under **Group key** in the order you want them to appear. The numbers beside selected columns show that order. To change the order, clear the selection and choose the columns again.

![The Columns view shows sample values, ordered keys and selected metrics](https://raw.githubusercontent.com/tokyo-rights-service/nanshe/v0.1.0-preview.3/site/columns-en.png)

- **One row per combination** — Select both store and product, then add Sum for units.
- **One row per store** — Select store alone. Add Distinct count for product to see how many different products each store sold.
- **Grand total** — Clear all keys and keep one or more metrics. An input with only headers produces only output headers.
- **Unique rows** — Clear the metrics and uncheck **Add row count** before selecting all keys. **Select all keys** skips columns with metrics. Select fewer keys to keep just their unique combinations.

Keys use exact text. Case, spaces, empty strings and leading zeros matter. The values `01` and `1` identify different groups. Results are ordered lexicographically by the selected keys, so `10` precedes `2`. The First and Last operations still follow input order within each group.

## Combine calculations

Choose a cell under **Metrics** and check one or more calculations. Choose **Apply**. A column can be a key or a metric source. To switch roles, first uncheck the key or choose **Clear selection** and **Apply**. The **+** beside a selected metric adds another copy for settings such as multiple percentiles. For example, calculate Sum, Mean and Maximum on revenue. The suggested names are based on the input column and operation. Enter your own names to avoid collisions or clarify what the figures mean. Changing a key, calculation, name or output format discards the previous preview. Run **Aggregate** again.

See [[Metrics|Metrics]] for empty fields, precision and text comparisons.
