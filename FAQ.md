# Frequently asked questions

### Why didn’t my pattern load?

Open **Saved patterns** and check that the file has the same columns, including unused ones. Check spelling, case, spaces and the header setting. Blank or duplicate names must appear in their original order. Only one pattern per layout applies automatically. You can still select a compatible manual [[pattern|Patterns]].

### Why is the output larger?

A transaction ID or timestamp may give every row its own group. Remove keys you do not need. Long joins, many metrics or conversion to UTF-8 can also increase bytes. Compare the size before saving.

### Why does the preview look correct but aggregation fails?

A row beyond the preview may have a different width, an invalid byte sequence or a nonnumeric field. Check the reported column and record. Data record numbers exclude the header. A quoted field can span multiple physical lines. Correct a copy of the file and use Reload.

### Where did my zeros go?

Keys and text operations preserve the original strings. Numeric results use canonical decimal values. Import identifiers as text when opening the result in a spreadsheet.

### Why is Save new file unavailable?

Complete a successful aggregation after the last settings change. If the chosen file exists, select another name. Also check permissions and free space.

### How much memory does a large table need?

Rows are read sequentially. Memory grows with the number of groups and metrics. Median and percentile retain numbers. Distinct count, mode and distinct joins track unique values. Joins can retain most of a source column. Start with a small number of keys and simple metrics on high-cardinality data.

### Can I preview a file in seere or edit it in nisaba?

Yes. Save the summary as CSV or TSV and open it in either application. nanshe works independently. No companion application is required.
