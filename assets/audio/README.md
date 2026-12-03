# Audio Assets

This folder contains small prototype audio clips selected for construction-site feedback.

## Sources

- `site_ambient.ogg`, `machine_loop_*.ogg`, `water_loop.ogg`, `stone*.ogg`, `metal*.ogg`, `switch_01.ogg`, `wood_hit_01.ogg`, and `item_pickup.ogg` come from OpenGameArt `100 CC0 SFX #2` by rubberduck.
  - Source: https://opengameart.org/content/100-cc0-sfx-2
  - License: Creative Commons CC0
- `reward.ogg` comes from Kenney UI Audio.
  - Source: https://kenney.nl/assets/ui-audio
  - License: Creative Commons CC0

## Usage Notes

- For levels 4 to 6, `contact-mixer` layers paddle-period scrapes, grit and wet material; `contact-winch` layers gear mesh with metal friction. The pump separates steady `contact-pumpFlow` from uneven `contact-pumpFlutter`. These are designed Foley derived from the local CC0 clips and synthesis, not field recordings of these machines. Rebuild just these four loops via `node scripts/render-contact-audio.mjs --plant`.

- Long loops are used for construction-site ambient sound and equipment operation.
- Short one-shots are layered with generated Web Audio tones for clearer gameplay feedback.
- These files are intentionally small and local so the game still runs without network access.
- `water_splash.ogg`, `soil_scrape.ogg`, and `concrete_hit.ogg` are short gameplay derivatives of the CC0 source clips above. They prevent long loops from stacking on repeated material contacts.
- The six `contact-*.ogg` loops are original edits of those local CC0 sources. Gravel, steel, wood and earth use overlapping fragments of their material recordings; hydraulics and drum add synthesized pump and eccentric frequencies. They are designed Foley, not recordings of the machines depicted. Regenerate with `node scripts/render-contact-audio.mjs` (ffmpeg required only for regeneration). In game, tool movement and material contact drive their envelopes independently of the engine.
