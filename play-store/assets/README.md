# Store assets

Generated from the same tokens and fonts the app ships.

| File | Size | Use |
| --- | --- | --- |
| `icon-512.png` | 512 x 512 | Play Store listing icon |
| `feature-graphic-1024x500.png` | 1024 x 500 | Play Store feature graphic |

Both are flat: Obsidian Forge ground, brand gradient mark, no transparency.

## Not here yet

Phone and tablet screenshots. These must be captured from a running build, not
composed, and they must show the shipping UI. A mocked screenshot that does not
match the app is a rejection risk and a trust problem.

Capture at 1080 x 2400, portrait, on a clean install with representative data.
Suggested set of six:

1. Live workout with the ember rest ring
2. Today dashboard with recovery cards
3. Pose coach overlay mid-set
4. Squad room with presence and chat
5. Profile recovery map and heatmap
6. PR trophy wall

## Regenerating the icon

The icon is the letter H in Hanken Grotesk Bold, filled with the Heat to Ember
gradient, centred on `#080808`. Re-export it from the design source with those
values; do not hand-edit the PNG.
