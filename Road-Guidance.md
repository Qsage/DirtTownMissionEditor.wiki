# Road Guidance

Select a mission, then activate Road (T). For a mission without road guidance, click the FROM point and then the TO point inside the map. Endpoints must differ. For an existing road, select its tree node or viewport geometry and edit its handles or properties.

Road fields are `from`, `to`, `width`, `window`, `from_reach` and `to_reach`. The endpoint pairs are X/Z coordinates. The editor does not establish the exact gameplay semantics of `window` or the reach parameters; test them in the game. Road guidance does not generate a physical road or edit terrain. Delete the road node to remove the guidance without deleting its mission.
