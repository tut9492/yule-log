# Yule Log

A tiny pixel yule log you build yourself. The whole scene is a 64 by 32 pixel grid.

- Ember pixels fall from the top. Stack them on the log.
- Two modes: Build a fire (no rules) and Play the game (fill 8 flame outlines, each bigger and faster).
- Turn it on and the pixels you laid become the fire: same pixels, same colours, moving.
- Turn it off and rebuild whenever you like.
- Finish a fire in the game and a window offers three choices: next fire, watch this fire, or freeform play.

## How to play

Press PLAY and a how-to-play window opens over the game, with short clips of the real game being played. It runs by itself, opens every time, and has Next, Back and Skip. The clips and images are in `tutorial/`.

## Controls

| Action | Keyboard | Mouse or touch |
|---|---|---|
| Move | Left and right arrows | Point at a column |
| Drop | Space or down arrow | Let go |
| Pause | P | Pause button |
| Fire on or off | Enter | Turn on button |
| Only the fire | F, Escape to leave | Full screen button |
| Menu | M | Menu button |
| Clear (Build a fire) | C | Clear button |

## Play it on the TV from your phone

1. Open the site on the big screen: the TV's own browser, or a laptop plugged into the TV.
2. Press PLAY once on that screen (this also lets the browser play sound). A QR code appears.
3. Scan the QR code with a phone. The phone becomes the controller: left, right, drop, play, pause, turn on, full screen. Hold the phone sideways like a game controller.

More than one phone can join. The phone and the screen talk to each other directly (WebRTC, through the free public PeerJS broker), so there is no server to run. If the TV has no usable browser, open the site on the phone and mirror the phone to the TV.

## Run it

There is no build step. Open `index.html` in a browser, or serve the folder with any static host. The phone controller needs the site to be served over http or https, not opened as a file.

## Fork it

The whole game is in one file, `index.html`. The fire colours, the grid size, the level shapes and the fall speeds are plain values near the top of each section.

## Credits and licence

- Code: MIT, see `LICENSE`.
- Phone controller: [PeerJS](https://peerjs.com) and [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator), both MIT, copied unchanged into `vendor/`.
- Pixel font: Press Start 2P, loaded from Google Fonts (SIL Open Font License).
- Fire sound (`fire.m4a`): a three-minute cut of "Fire Crackling" by SoundReality, from Pixabay, used under the [Pixabay Content License](https://pixabay.com/service/license-summary/). The sound keeps that licence; it is not covered by the MIT licence, and it should not be redistributed on its own.
