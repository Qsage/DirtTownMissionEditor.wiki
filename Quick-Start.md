# Quick Start

1. Open an existing map using **File > Open map**.
2. Select a mission or use **New Mission**.
3. Add a task and choose its kind.
4. Edit its parameters in Properties.
5. Adjust its geometry if applicable.
6. Save and test the edited map in the game.

Keep a separate copy of the complete map folder before significant edits.

## Workspace

The left panel is the mission explorer; the central viewport shows mission geometry and an optional map preview; the right panel contains editable properties. The top toolbar includes Save and history controls. The status bar reports loading, warnings and editing status. A leading asterisk in the window title and a gold map information label indicate unsaved changes.

## Open a map and preview

Use File > Open map or the Open button. Select the map `.toml`, not a material catalog or preview image. The editor derives the square map extent from site data. Coordinates use X to the right and Z downward in the viewport.

The preview loader searches the TOML directory for `.preview.jpg` using these stems in order: site name with whitespace replaced by underscores; site name with whitespace removed; TOML filename without extension. For example, `quary_optimized.toml` can use `quary_optimized.preview.jpg`. A standard 1280 × 720 preview is cropped to its central square for display. If a matching JPG is missing or unreadable, geometry editing is still available. The preview is a visual reference, not a heightmap or terrain simulator.

Scroll the mouse wheel to zoom. Drag empty viewport space with the left mouse button to pan. Double-click a task in the mission tree to frame it. Fit Map returns to the full map.
