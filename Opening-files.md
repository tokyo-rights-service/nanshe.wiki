# Opening files

Drop one or more local files into the window or choose **File → Open files**. Each opens in a separate tab. Press **Ctrl+W** to close the current idle tab. On macOS use Command instead of Ctrl.

1. Under **Import**, confirm CSV for commas or TSV for tabs. The extension sets the initial choice. Override it if all fields appear in a single column.
2. Start with UTF-8. A UTF-8 byte order mark is recognized. If decoding fails, select Shift_JIS, GBK or EUC-KR as appropriate. Check actual text in the preview. More than one encoding can accept the same bytes.
3. Clear **First row as headers** when the first record contains data. Generated names start at C1. Blank headers receive a positional name and repeated names gain numbered suffixes.
4. Inspect the first 200 records and hover over clipped cells to read more. The display uses spaces for line breaks. The stored values retain them.

Use double quotes around fields containing separators or line breaks. Inside a quoted field, write a literal quote twice. Keep the same number of fields in every record. Completely empty physical lines are skipped. A quoted empty field is an empty string.

Choose **Reload** after another program changes the file. Reload discards the previous result. Changes to the column names can reset your settings. Confirm the keys before running again.
