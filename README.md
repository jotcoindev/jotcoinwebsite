# Jotcoin Website v7

The logo is an RGBA transparent PNG. The HTML has no background image, overlay, pseudo-element, glow, frame, shadow or panel behind the hero coin.

## Local preview

From this directory run `python3 -m http.server 8093`, then open `http://localhost:8093/`.

## GitHub Pages

Upload all files and the assets folder to the publishing branch root. Enable Settings > Pages > Deploy from branch.

## V9 cursor effect
Subtle copper PCB-style traces appear near the mouse cursor and fade out. No external dependencies. Disabled on touch devices and when reduced motion is requested. The V7 layout and background are unchanged.


## V10 interaction update
The mouse-trail circuit effect is now deliberately sparse, with one or occasionally two longer paths at a time, irregular 45/90-degree routing, wider spacing and slower fading. The original V7 look and logo are unchanged.

## v11 visual changes
- PCB cursor trails rebuilt with long segments, rare branches and three-layer copper/orange/gold glow.
- The original v7 layout, logo, background, links and no-stat-bar setup remain unchanged.
- Animation respects reduced-motion preference and ignores touch devices.

## v12 circuit animation tuning
- Circuit drawing speeds increased 50% vs v11 (growth duration divided by 1.5).
- Cursor triggers approximately 25% more frequently (240 ms → 192 ms, movement threshold 110 px → 88 px).
- Visual design, copper glow, and all page sections remain unchanged.
