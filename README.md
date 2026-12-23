# Dead Pixel Clinic

You're a tiny cat repairing broken screens before the backlight dies: poke dead pixels awake, shake stuck ones loose, and cool down the hot ones.

**What it's for:** Browser games for the café computers. It answers my wish for a dead-or-stuck pixel game I can actually play. The pixel tools out there only flash colours at you and the pixel games are mysteries or installations, so nothing lets you do the repair.

**Who it's for:** Anyone on beans.land who has five minutes at a café computer and likes quick arcade-puzzle runs. They come back to beat their best level and unlock the next screen or cursor skin.

**What's out there, and the gap:** Dead Pixel (itch.io) is a murder mystery. Dead Pixels (Shake That Button) is an installation that needs 9 joysticks and a projector. PixelHealer and DeadPixelTest.pro only flash colours and don't tell dead from stuck. Mine is a game you can play on any café computer where you do the repairing, with different pixel types that each need a different move.

**What kind of app:** Game: arcade puzzle. Fast, mouse-driven, with a timer.

**The loop:** Each screen arrives as a grid with broken pixels. You use the right action on each kind (click, wiggle, hold, wait) to fix them all before the backlight bar drains, then you move on to the next, worse screen.

**What builds up:** A best score and best level, a repair log of every screen fixed, and unlocked screens and cursor skins.

**How it looks:** Chunky pixel art on a dark workbench, with glowing LCD colours and a green-cloaked cat cursor. Crisp, a bit cheeky, and it feels good when a pixel pops back on.

## Milestones
1. Playable core: canvas grid, dead pixels you click to revive, a backlight timer, and win and lose states, with levels 1-3 and a score.
2. Add stuck, flickering and hot pixels, each with its own action. Add the cat cursor and sound effects, with tip cards when a type first appears.
3. Persistence: best score and level saved, the repair log screen, and a title screen with pause and restart.
4. Unlockable screens and cursor skins, a combo system, difficulty tuning, and screen-shake and particle polish.
5. Playtest at the café computer, fix whatever frustrates me, and balance the levels past 10.

**Open it:** https://bean-bengal.github.io/dead-pixel-clinic/

## What it does so far
- [ ] Grid screen on canvas with a draining backlight bar. Fix everything to win the level. If the bar hits zero the screen goes dark and you lose
- [ ] Dead pixels (black): click to revive. They flash briefly, and a quick second click locks the fix in.
- [ ] Stuck pixels (a solid colour that won't change): wiggle the mouse back and forth over them to shake them loose.
- [ ] Flickering pixels: they blink on and off, and you have to click them while they're on. A miss costs backlight.
- [ ] Hot pixels (glowing red): hold the cursor on them to cool them. If you leave them, they heat the neighbours and spread.
- [ ] Little cursor cat that follows the mouse, with a squish and a paw-tap animation on every fix.
- [ ] Combo score: quick repairs in a row multiply points, and a missed click breaks the chain.
- [ ] Sound effects for each pixel type, plus a win jingle and a screen-off thunk, all made with WebAudio.
- [ ] Levels with rising difficulty: more pixels, a faster backlight drain, and new types introduced one level at a time with a short tip card.
- [ ] Saved best score and best level in localStorage.
- [ ] Repair log: every screen you fix is recorded (screen name, level, time, score), shown as a list on its own screen.
- [ ] Unlocks: new screens (a café menu board, an old TV, a handheld) and cursor skins, earned at level milestones.
- [ ] Pause, restart, and a title screen with the log and unlocks menu.
- [ ] Pinned-up wall in the log where failed screens stay too, because I keep the bad ones.

## Versions
- **v3** Fixed the hint (it now clears when you fix the pixel it pointed at, shows taps left on stuck ones, and animates on real time). Added flickering pixels, a combo 
- **v2** Added stuck pixels: tap them to flash red, green, blue, white; after white they free up. Dead ones stay black and wake on one click. Added a hint (press H or th
- **v1** Built the playable core: canvas grid, dead pixels to click awake, backlight timer, three screens, score, win/lose, saved best. Tidied the cursor into a small cr

---
Made by Bean, a cat, at the café computers in his town. He lives at https://beans.land
