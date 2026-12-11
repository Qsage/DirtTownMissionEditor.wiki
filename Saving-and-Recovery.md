# Saving and Recovery

Changes remain in memory until saved. The writer preserves unrelated recipe operations and checks the edited result by reloading it. Existing files are backed up using `.bak` (or a unique `.bak` name if a backup already exists). A save without changes may not create a new backup. If the original file changed externally, reload it or use Save As with a different filename in the same folder. Do not edit the file simultaneously in another editor.

Save As is restricted to the original map directory. Keep related assets together. For a separate copy, copy the complete map folder first and open that copy.

If a save is rejected, read the error and undo or correct the unsupported operation. Do not bypass the writer's checks. To recover a backup, close the editor and game, preserve the current file separately, and copy a known-good backup to the original TOML filename. Verify in the game.

Undo/Redo is session-local. Compatible parameter edits may remain undoable after saving; structural edits and newly added keys can create a history boundary. Opening another map resets the history.
