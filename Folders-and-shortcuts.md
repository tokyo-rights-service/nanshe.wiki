# Folders and shortcuts

## Browse files

Drag a folder into the window or choose **File → Add folder**. Add more than one folder to work across locations. Expand a directory to list its subfolders and all regular files. nanshe skips symbolic links and Windows reparse points in the tree.

Open CSV, TSV, TXT and extensionless tables directly from **Folders**. Selecting an unsupported file displays a message and keeps your active table intact. For delimited text saved with another extension, choose [[File → Open from all files|Opening-files]].

- Type part of a filename in **Filter**. The filter checks files in expanded folders, ignoring case. Directories stay visible so you can expand them.
- Click a file to open it. From the filter, press **↓** to select the first matching file or **↑** for the last one. Use the arrow keys to move and **Enter** to open the selection. Selecting an open file returns to its tab.
- Use **Refresh folders** to pick up changes on disk. This updates the file list. Choose **File → Reload** to reread the active table.
- Choose **View → Reveal active file** to clear the filter, expand the path and select the file. If needed, nanshe adds its parent folder. The bundled sample uses a temporary file and does not offer this command.
- Hover over a root folder and click **×** to remove it from the list. Its files and open tabs stay intact.

Drag the **right edge of Folders** to adjust the width. The handle changes color when you point at it. The normal range is 168–416 logical pixels. Making the window narrower can temporarily limit the width. Widen it again to restore the previous value. The chosen width survives restart. Folder paths and open tabs are session-only.

The lower section of the folder view lists [[saved patterns|Patterns]]. Use **Columns** to configure the table. After aggregation, use **Source**, **Split** or **Summary** to choose which tables to display.

## Commands

Hover over a toolbar icon for its command and shortcut. Press **F10**, use **←** and **→** to change menus, **↑** and **↓** to select a command, then press **Enter**. **Esc** closes the menu. The command palette searches names in all four languages and also accepts shortcut text.

Use Command instead of Ctrl on a Mac.

| Keys | Action |
| --- | --- |
| Ctrl+O | Open files |
| Ctrl+Shift+O | Add folder |
| Ctrl+B | Toggle Folders |
| Ctrl+Shift+B | Return to Columns |
| Ctrl+F | Find a column in Columns |
| Ctrl+R | Reload the source and discard its result |
| Ctrl+Z / Ctrl+Shift+Z | Undo or redo a change to the aggregation plan outside text inputs |
| Ctrl+Enter | Aggregate all records |
| Ctrl+S | Save the completed result to a new file |
| Ctrl+Shift+D | Duplicate the tab with its current settings |
| Ctrl+Tab / Ctrl+Shift+Tab | Next or previous tab |
| Ctrl+W | Close the active idle tab |
| Ctrl+Shift+P | Open the command palette |
| Ctrl+, | Open Settings |

Changes to the keys, metrics, aliases or output format invalidate the result. Undo or redo restores settings. Run **Aggregate** to rebuild the result. Reload clears this tab's settings history. Duplicate a tab before comparing two different plans.

The gear at the top right opens **Settings**. Choose the display language and a light or dark appearance. Select **About nanshe** to check the app version.
