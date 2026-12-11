# Troubleshooting

| Symptom | Action |
| --- | --- |
| App requests a runtime | Install .NET 10 Desktop Runtime x64 from Microsoft's official download page. |
| App does not launch | Extract all files, keep dependencies together and check the runtime architecture. |
| No background image | Check the JPG filename and location; the map can still be edited without it. |
| Materials unavailable | Check that `material.toml` is beside the executable. |
| Save rejected | Read the error; undo unsupported changes or fix invalid fields. |
| Settings not persisted | Use a writable folder and close the editor normally. |
| Mission differs in game | Restore a backup and report the task kind, parameters, editor/game versions and reproduction steps. |
