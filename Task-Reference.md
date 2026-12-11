# Task Reference

The following is the editor's registered task catalog, not a definitive specification of game mechanics. Parameter names are the actual TOML keys. Existing maps may contain additional parameters; game-side requirements should be verified before publishing a map.

| Kind | Default task name | Geometry | Registered specific fields |
| --- | --- | --- | --- |
| `level` | pad | Rectangle | `height`, `tolerance`, `share` |
| `reach` | goal | Circle | `machine` |
| `fill` | bay | Rectangle | `material`, `tonnes` |
| `find` | loader | Global | `machine` |
| `rock` | boulder | Rectangle | `half_min`, `count` |
| `clear` | lot | Rectangle | `stones`, `half_min` |
| `stones` | yard | Rectangle | `half_min` |
| `strip` | lot | Rectangle | `material`, `tolerance`, `share` |
| `island` | island | Circle | `depth` |
| `sold` | gravel | Global | `material`, `tonnes` |
| `crush` | gravel | Global | `material`, `tonnes` |
| `blast` | rock | Global | `material`, `count` |
| `track` | track | Global | `length` |
| `laps` | laps | Global | `length`, `count` |
| `drop` | cliff drop | Global | `height` |
| `todo` | job | Global | None registered |
| `pile` | pile of gravel | Rectangle | `material`, `height`, `to`, `step`, `share`, `spoiled` |
| `blown` | pillar | Rectangle | `material`, `height`, `share` |
| `gap` | gap | Rectangle | `machine` |
| `drain` | swamp | Rectangle | `depth`, `share` |
| `rescue` | area | Rectangle | `machine` |
| `cover` | beach | Rectangle | `material`, `depth`, `share` |
| `scrub` | track | Rectangle | `share` |

Rectangle geometry uses `x`, `z`, `sx`, `sz`, `yaw_deg`; circle geometry uses `x`, `z`, `radius`. Common fields include name, progress/completion text and payment. Material and machine values must make sense for the target game map. Do not infer the meaning of undocumented game fields solely from their names.
