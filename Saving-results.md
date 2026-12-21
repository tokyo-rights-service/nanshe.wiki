# Saving results

Choose **CSV** or **TSV** under **Output**, then select **Aggregate** or press **Ctrl+Enter**. Use Command on a Mac. The app reads the complete input and writes a temporary summary. While aggregation is running, you can cancel or switch tabs.

The comparison strip shows source and result data records, bytes including headers, and percentage change in bytes. A negative percentage means a smaller file. For example, changing 2,804 bytes to 215 saves 2,589 bytes, about 92.3%. The preview is limited to the first 200 records in each table. The saved file contains all output records.

Choose **Save new file** or press **Ctrl+S**. Pick an unused name with the correct extension. The default adds `_summary` to the original name. Existing files, including the input, are protected even if the system dialog offers to replace one. The result is UTF-8 without a BOM, with LF record endings and a header row. Fields containing separators, quotes or line breaks are quoted.

The saved values come from the completed run. If someone edits the source afterwards, reload it and run again to include those changes. A summary cannot restore discarded rows. Keep the source for audit or reprocessing.

## Local data

Allow temporary storage for the complete summary and space at the destination for a staged copy. Closing a tab normally removes its temporary result. A crash can leave temporary data on disk. The files are plain text. Treat exported values as data, particularly if a spreadsheet could interpret them as formulas.
