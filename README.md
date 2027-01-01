# Letter Life

**[Play it here](https://flavadeva.github.io/letter-life-web/):** https://flavadeva.github.io/letter-life-web/

**Conway's Game of Life meets the English language, and you can play along.**

[![Letter Life in play: colored letters bonded into chains, hunters with outlines, words in white, and a row of found words along the bottom](screenshot.png)](https://flavadeva.github.io/letter-life-web/)

Letter Life is a restless soup of letters that evolves on its own. Letters drift in, latch together, fold into strange creatures, snap apart and hunt each other, and now and then they spell something. Sit back and watch, or dive in and match the words before they break up. It runs in a web browser on a computer, tablet or phone.

## What happens in the soup

- Letters drift in from the edges and join into chains.
- New letters arrive as often as they are used in English, so you see lots of E and hardly any Z.
- Chains fold into shapes, and sometimes snap.
- Chains of 5 or more letters become hunters, with an outline, and eat shorter ones.
- A hunter that goes hungry starts shedding letters.
- Letters that spell a word turn white. Words help hold their chains together.

## Matching words

Words that show up in the soup are listed along the bottom. Tap a white word in the soup and the matching word at the bottom, in either order. The bottom words stay bright while the soup still spells them and turn gray once they break up or you've matched them.

A match scores 10 points per letter, multiplied by the speed setting. There is no time limit.

## Why the colors?

Letters are colored by the kind of sound they make. White means the letters spell a word.

| Letters | What they share |
| --- | --- |
| ![A E I O U](colors/green.svg) | Vowels: open sounds, with air flowing freely |
| ![P B T D K G C J Q](colors/red.svg) | Stops: the air is blocked, then released |
| ![S F V Z H X](colors/yellow.svg) | Hissers: air hisses or breathes through |
| ![M N](colors/purple.svg) | Hummers: a hum through the nose |
| ![L R W Y](colors/blue.svg) | Flowing: smooth, gliding sounds |

## Controls

| Control | What it does |
| --- | --- |
| Speed (top left) | From 0.25x, calm, to 10x, frantic |
| Reset (top right, or the R key) | Starts over and clears the score |
| Lock max | Keeps the letter limit the same when the play area changes size |
| Pinch (phones and tablets) | Zooms out for a bigger play area, and back in |
| Resize the window (computers) | A bigger window gives a bigger play area |

The numbers on the top bar show the number of letters in play, the max, and the play area size.

If it runs slowly, zoom back in, lower the speed or press Reset.

For comments or questions, see the [Discussions tab](https://github.com/flavadeva/letter-life-web/discussions).

## Credits

Made by [flavadeva](https://github.com/flavadeva).

The word list comes from SCOWL. See [SCOWL-Copyright.txt](SCOWL-Copyright.txt).
