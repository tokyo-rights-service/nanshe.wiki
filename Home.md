# nanshe user guide

Use nanshe when you need one row per store, product, date or other combination of columns. You decide which details to keep. The desktop app works locally and leaves the input file unchanged.

[Website](https://nanshe.rights.tokyo/) · [Download the Windows preview](https://github.com/tokyo-rights-service/nanshe/releases/tag/v0.1.0-preview.3) · [Source code](https://github.com/tokyo-rights-service/nanshe)

## Your first summary

Choose **File → Try sample data**. The source and result appear together. The two highlighted columns are the group keys. Each output row describes one store and product. The remaining columns contain the sum of units, total revenue and number of orders.

| store | product | units_sum | revenue_sum | rows |
| --- | --- | ---: | ---: | ---: |
| 01 | Bagel | 99 | 297 | 12 |
| 01 | Coffee | 96 | 384 | 12 |
| 01 | Toast | 93 | 465 | 12 |

![Source orders above the summary, with 108 records reduced to nine](https://raw.githubusercontent.com/tokyo-rights-service/nanshe/v0.1.0-preview.3/site/summary-en.png)

In **Columns**, clear **product** and aggregate again. Store 01 now occupies one row with 288 units, revenue of 1,146 and 36 orders. Choose **Save new file**. Keep the original if you might need individual orders again.

## Repeat the same summary

Open **Columns** and choose **Register pattern**. Save the store totals as a named pattern, then open another file with the same five column names. The pattern can restore your choices after a restart, even if the columns have moved. Check the samples and choose **Aggregate** to run it. See [[Saved patterns|Patterns]] for headerless files and multiple patterns.

## Learn more

- [[Install the app and choose your language|Installation]]
- [[Open files and adjust import settings|Opening-files]]
- [[Browse folders, resize panels and use keyboard shortcuts|Folders-and-shortcuts]]
- [[Group by several columns or remove duplicates|Grouping]]
- [[Register and reuse a pattern|Patterns]]
- [[Compare the 24 operations|Metrics]]
- [[Understand file sizes and save results|Saving-results]]
- [[Troubleshoot errors and performance|FAQ]]
- [[Build and test the app|Build-and-test]]
