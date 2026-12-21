# Saved patterns

A pattern keeps the key order, metrics and their output order, custom output names, percentile settings, text separators and CSV or TSV output format. The input encoding and delimiter remain specific to each file.

## Register a pattern

1. In **Columns**, check the group keys in output order. Select one or more metrics on the other columns. Use **Add row count** for a group count.
2. Choose **Register pattern** and enter a unique name. Check the column matching rule, key order and output fields.
3. Leave **Apply automatically to matching files** checked to use these settings whenever you open a matching table. Choose **Register**. Registration saves immediately, even if you close nanshe before running an aggregation.

![Register pattern shows the matching rule, keys, output columns and automatic selection](https://raw.githubusercontent.com/tokyo-rights-service/nanshe/v0.1.0-preview.2/site/register-en.png)

There can be one automatic pattern per column layout. Registering another automatic pattern for that layout keeps the previous one available for manual use. Uncheck automatic application to register a manual alternative. Applying a pattern sets the controls. Choose **Aggregate** to run it, then review the result before saving.

## How columns match

- **Named columns** must have exactly the same names, including case, spaces and unused columns. They can be in a different order. For example, a pattern saved with store, product and units also works with units, store and product. The output keeps the original key and metric order.
- **Blank or repeated column names** require the same original header row in the same order to avoid ambiguous matches.
- **No header row** requires clearing **First row as headers** when opening the file. Matching then uses the number and positions of the columns. Verify the sample values before aggregating. Different tables can have the same width.

## Reuse and remove

Select a name under **Saved patterns** in the folder view or open **Data → Saved patterns**. Incompatible patterns are disabled. Applying a different plan clears the previous result. **Undo** restores the previous settings. Select **×** beside a pattern and confirm to remove it. This leaves existing tables and files intact.

Patterns persist in the local settings folder as `patterns-v1.json`. This plain text file contains column names and settings, including any custom labels or separators. It excludes input paths and data rows. Check the header setting before registering, especially if the first row contains sensitive data. If two instances edit the list, reopen nanshe to load the latest version before saving again.
