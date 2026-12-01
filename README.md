# Cascade Climber

A tiny-jeep browser game with two modes. It is a single `index.html` file with no build step and no dependencies.

## Modes

**📸 Photo Finish**: Upload any photo and drive from its left edge to its right edge.
- Hill height comes from each column's brightness blended with the subject's outline, so a portrait's head and shoulders become a mountain.
- The photo is the world: the ground is filled with your image, and the sky is a dimmed, blurred copy.
- The color at the surface line sets the terrain type: green is grass (grippy), blue is ice (slippery), very dark is mud (slow), saturated red is a boost pad, and yellow or magenta is bouncy. Anything else is rock.
- Every uphill is capped so it stays climbable (gentler on ice and mud). The jeep can't die: it rights itself after a tumble.
- Best time is saved per photo.

**🎵 Audio Dash**: Upload a song and race a downhill soapbox course built from it.
- Strong hits (bass and energy onsets) become kickers with the lip right on the beat. Lighter hits become bumps, and louder sections get steeper.
- Note collectibles arc over each jump.
- Scoring: airtime, front and back flips, perfect landings, notes, a combo multiplier up to ×5, distance, and a bonus for beating the song to the finish.
- A pink beat marker shows where the music is on the course.

Both modes include a built-in sample (a generated photo and a synthesized beat) for quick testing.

## Controls

| Action | Keyboard | Touch |
|---|---|---|
| Gas | ↑ / W (→ / D also works) | ▶ |
| Brake / reverse | ↓ / S (← / A also works) | ◀ |
| Hop | Space | HOP |
| Frontflip / backflip (in air) | → / ← (↑ doesn't spin) | ▶ / ◀ |
| Flip upright | R | — |
| Pause | Esc / P | II |

You can also drag and drop an image or audio file onto the page.

## Run

Open `index.html` in a browser, or serve the folder with any static host (GitHub Pages or Vercel).
