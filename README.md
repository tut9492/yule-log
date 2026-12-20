# Yule Log

A tiny pixel yule log you build yourself. The whole scene is a 64 by 32 pixel grid.

- Ember pixels fall from the top. Stack them on the log.
- Land each pixel touching the last one and the notes climb. Ten in a row earns a rare ember.
- Turn it on and the pixels you laid become the fire: same pixels, same colours, moving.
- Turn it off and rebuild whenever you like.

## Controls

| Action | Keyboard | Mouse or touch |
|---|---|---|
| Move | Left and right arrows | Point at a column |
| Drop | Space or down arrow | Let go |
| Pause | P | Pause button |
| Fire on or off | Enter | Turn on button |

## Run it

There is no build step and no dependencies. Open `index.html` in a browser, or serve the folder with any static host.

## Fork it

Everything is in one file, `index.html`. The fire colours, the grid size, the streak length and the notes are plain values near the top of each section.

## Credits and licence

- Code: MIT, see `LICENSE`.
- Fire sound (`fire.m4a`): edited from ["WWS Bonfireburning"](https://commons.wikimedia.org/wiki/File:WWS_Bonfireburning.ogg) by Work With Sounds / Werstas, licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Background voices were filtered out and one second was cut. The sound keeps its own licence; it is not covered by the MIT licence.
