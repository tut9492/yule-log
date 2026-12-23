# Yule Log

A tiny pixel yule log you build yourself, then burn. The whole scene is a 64 by 32 pixel grid, and the whole game is one HTML file.

**Play it: [yule.tut.house](https://yule.tut.house)**

![The pixel yule log burning in a white brick fireplace](og.png)

Made to be played on the living room TV with a phone as the controller. Free to fork and turn into your own game, as long as you do not sell it or make money from it (see the licence below).

- A little elf floats over the fireplace holding the next ember. Move him left and right, then drop it on the log.
- Two modes: Build a fire (no rules) and Play the game (fill 8 flame outlines, each bigger than the last).
- Turn it on and the pixels you laid become the fire: same pixels, same colours, moving.
- Turn it off and rebuild whenever you like.
- In the game, one pixel outside the outline turns the fire to ash and you start that fire again.
- Finish a fire in the game and a window offers three choices: next fire, watch this fire, or freeform play.

## How to play

Press PLAY and a how-to-play window opens over the game, with short clips of the real game being played. It runs by itself, opens every time, and has Next, Back and Skip. The clips and images are in `tutorial/`.

## Controls

| Action | Keyboard | Mouse or touch |
|---|---|---|
| Move the elf | Left and right arrows | Point at a column |
| Drop | Space or down arrow | Let go |
| Pause | P | Pause button |
| Fire on or off | Enter | Turn on / Turn off button |
| Only the fire | F, Escape to leave | Full screen button |
| Menu | M | Menu button |
| Clear (Build a fire) | C | Clear button |

## Play it on the TV from your phone

1. Open the site on the big screen: the TV's own browser, or a laptop plugged into the TV.
2. Press PLAY once on that screen (this also lets the browser play sound). A QR code appears.
3. Scan the QR code with a phone. The phone becomes the controller: left, right, drop, play, pause, turn on and off, full screen. Hold the phone sideways like a game controller.

More than one phone can join. The phone and the screen talk to each other directly (WebRTC, through the free public PeerJS broker), so there is no server to run. If the TV has no usable browser, open the site on the phone and mirror the phone to the TV.

## Run it

There is no build step. Open `index.html` in a browser, or serve the folder with any static host. The phone controller needs the site to be served over http or https, not opened as a file.

## Fork it and make your own

Fork the repo (or press "Use this template"), edit `index.html`, and put the folder on any static host. GitHub Pages, Vercel and Netlify all work with no settings.

Everything is in `index.html`, in labelled sections. Search for these names:

| To change | Look for |
|---|---|
| Fire colours, coolest to hottest | `FIRE` |
| The fireplace, bricks and log | the section `the still scene` |
| Number of levels | `LEVELS` |
| Shape of each level (half width, height) | `HALF`, `TALL` and `outline()` |
| The elf | `ELF` (his pixels) and `ELFC` (his colours) |
| Game music | `music.m4a` |
| Block sizes in Build a fire | `SIZES` |
| How the fire moves when lit | `flame()` and `burn()` |
| How-to-play slides | `HOW`, with the clips in `tutorial/` |
| How many phones can join | `MAX_PHONES` |

Before you share your own version:

- Change the phone room name. Search for `yule-log-tv-` (it appears twice) and use your own prefix, so your players' codes never collide with this game's.
- Swap `tut-logo.png` and the "built by" link at the bottom of the page for your own. The Tut logo is not licensed for reuse.
- Keep the `LICENSE` file, including its "Required Notice" line, in your copy.
- Replace `og.png`, `favicon.png` and `apple-touch-icon.png`, and the address in the sharing tags at the top of `index.html`.
- Delete the `redirects` block in `vercel.json`. It only forwards this game's old address.
- Keep the fire sound credit, or use your own sound (see below).

Testing tip: add `#fire=5` to the address to jump to level 5, or `#fire=5-on` to see it lit. These never touch your saved game.

## Credits and licence

- Code and art: free for noncommercial use under the [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0), see `LICENSE`. You may play it, copy it, fork it and build your own game from it. You may not sell it or use it, or a version of it, to make money without written permission from Tut.
- Phone controller: [PeerJS](https://peerjs.com) and [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator), both MIT, copied unchanged into `vendor/`.
- Pixel font: Press Start 2P, loaded from Google Fonts (SIL Open Font License).
- Game music (`music.m4a`): a chiptune of "Jingle Bells" and "Deck the Halls", both public domain, generated for this game. It plays on every screen except while the fire is lit.
- Fire sound (`fire.m4a`): a three-minute cut of "Fire Crackling" by SoundReality, from Pixabay, used under the [Pixabay Content License](https://pixabay.com/service/license-summary/). The sound keeps that licence; it is not covered by the MIT licence, and it should not be redistributed on its own.
