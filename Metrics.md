# Metrics

![Choosing Sum for revenue and setting its output name](https://raw.githubusercontent.com/tokyo-rights-service/nanshe/v0.1.0-preview.3/site/metrics-en.png)

Choose **Metrics** on the relevant row in **Columns**. Use **Add row count** below the table for a count independent of any source column. All except Row count take one source column. Numeric operations are disabled if a nonempty sample value cannot be parsed as a number. The full run checks every record. Empty means a field of zero length. Whitespace is significant in text. Numeric operations trim surrounding whitespace and require a number after trimming.

| Operation | Meaning |
| --- | --- |
| Row count | All records in the group |
| Nonempty count | Records with a value |
| Empty count | Records with an empty field |
| Distinct count | Number of different nonempty strings |
| Sum | Sum of the numbers |
| Mean | Sum divided by the number of numeric values |
| Minimum | Smallest number |
| Maximum | Largest number |
| Range | Maximum minus minimum |
| Median | 50th percentile |
| Percentile | Choose a whole percentage from 0 to 100, initially 95 |
| Population variance | Mean squared deviation from the mean |
| Sample variance | Sum of squared deviations divided by n − 1 |
| Population std. dev. | Square root of population variance |
| Sample std. dev. | Square root of sample variance |
| Mode | Most frequent nonempty text, with ties resolved by the smallest text value |
| First | First field, even if empty |
| Last | Last field, even if empty |
| First nonempty | Earliest nonempty field |
| Last nonempty | Latest nonempty field |
| Text minimum | Lexicographically smallest nonempty string |
| Text maximum | Lexicographically largest nonempty string |
| Join | Nonempty strings in source order with a configurable separator |
| Join distinct | Each nonempty string once, in order of first appearance |

Numeric calculations skip empty fields. When no numbers remain, they return an empty field. Sample statistics need two or more numbers. Counts can return zero. String comparisons are case-sensitive and use Unicode order without locale-specific sorting. For text, `01` and `1` are different. For a numeric sum they each contribute one.

## Decimal values

Enter a plain decimal with an optional sign, up to 80 digits before the point and 18 after it. Group separators, currency signs and exponents stop numeric aggregation. Use a period for the decimal point. nanshe uses arbitrary-size integers for intermediate sums and products. Division and interpolation round to 18 fractional places, with ties away from zero. Unnecessary trailing fractional zeros are removed.

For percentile p, sort the n numbers and interpolate at zero-based position (n − 1) × p / 100. For 1, 2, 2, 3 the 95th percentile is 2.85. Set p to 0 or 100 for the endpoints.
