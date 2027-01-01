# Modchart JSON format

Each song uses one file named after its lower-case song ID:

`mods/Portable-Modchart/data/modcharts/<song-id>.json`

The editor creates this file automatically when you press **S**.

## Structure

- `version`: currently `1`.
- `song`: song ID for reference.
- `events`: ordered list of transform events.

Each event contains:

| Field | Meaning |
|---|---|
| `beat` | Start beat, including fractional beats. |
| `duration` | Transition length in beats. Use 0 for an instant change. |
| `target` | `both`, `player`, or `opponent`. |
| `lane` | `-1` for all lanes, or `0` to `3` for left, down, up, right. |
| `property` | `x`, `y`, `angle`, `scaleX`, `scaleY`, or `alpha`. |
| `value` | Target value. |
| `ease` | `linear`, `quadIn`, `quadOut`, `quadInOut`, `cubeOut`, or `sineOut`. |

The runtime calculates each event's starting value from earlier events on the same property/target/lane track. The editor also writes internal `from`, `fromPlayer`, `fromOpponent`, and `order` fields. They are recalculated or maintained by the editor when the chart loads and saves; hand-written charts can omit them.

X/Y values are pixel offsets, angle is in degrees, and scale/alpha values are additive. For example, `scaleX: 0.25` means 125% of the unmodified scale, and `alpha: -0.5` means 50% opacity. Add a later event targeting 0 to return the property to its original value.

See `template.json` for a complete example.
