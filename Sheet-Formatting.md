# Sheet Formatting

The `sheet` field defines how the task row appears on the mission sheet during gameplay.

Use `{}` as a placeholder for the task's progress figures, including the target and units where applicable.

```toml
sheet = "Delivered quartz gravel: {}"
```

Illustrative in-game result:

```text
Delivered quartz gravel: 12.3 of 40 t
```

Leave the field empty to use the game's default wording with the task name. The editor stores the template as text; the game performs the substitution.
