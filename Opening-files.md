# Opening files

Drop one or more local files into the window or choose **File → Open files**. The default filter lists CSV, TSV and TXT. Choose **File → Open from all files** to select exports with no extension or other suffixes such as `.dat`. On Windows and Linux you can also select **All files** in the standard picker. Each table opens in a separate tab. Press **Ctrl+W** to close the current idle tab. On macOS use Command instead of Ctrl.

The all-files option changes which names you can select. The input must still be comma- or tab-separated text. For example, export an Excel workbook as CSV before opening it.

1. Above the column list, confirm CSV for commas or TSV for tabs. Files ending in `.csv` or `.tsv` use that format initially. For other names, nanshe checks the first nonempty record within the first 64 KiB, ignoring separators inside quotes. Tabs take priority over commas. Single-column TXT defaults to TSV. Other names require a detectable separator. Override the format if necessary.
2. Start with UTF-8. A UTF-8 byte order mark is recognized. If decoding fails, select Shift_JIS, GBK or EUC-KR as appropriate. Check actual text in the preview. More than one encoding can accept the same bytes.
3. Clear **First row as headers** when the first record contains data. Generated names start at C1. Blank headers receive a positional name and repeated names gain numbered suffixes.
4. Choose **Source** to inspect up to 200 records and hover over clipped cells to read more. The display uses spaces for line breaks. The stored values retain them.

Use double quotes around fields containing separators or line breaks. Inside a quoted field, write a literal quote twice. Keep the same number of fields in every record. Completely empty physical lines are skipped. A quoted empty field is an empty string.

Choose **Reload** after another program changes the file. Reload discards the previous result. Changes to the column names can reset your settings. Confirm the keys before running again.
