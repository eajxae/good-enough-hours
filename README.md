# Good Enough Hours

A small pixel-art web app. Someone is working late at their desk. Every so often they look up, and the window shows what they are imagining. Then they get back to it.

**[Open the live app](https://eajxae.github.io/good-enough-hours/)**

The idea behind it: a finished thing that gets shared beats a perfect thing that never does.

![The character looking up at a daydream of a beach at sunset](docs/daydream.png)

## What it does

- The character types for a while, stretches and yawns, then looks up, and the window fades into a daydream.
- Now and then they get up to sort the bookshelf by colour, water the plant, or play fetch with the puppy.
- The sky, the wall clock and the calendar follow your local time. Today is marked in red.
- A slider lets you preview the sky at any hour.
- The sticky notes on the wall open the latest devlog entry.

![The same room at night, with the character sorting the bookshelf](docs/night.png)

## Run it

Open `index.html` in a browser. There is no build step and nothing to install. The whole scene is drawn in code on one small canvas (272 by 160 pixels) and scaled up.

## Devlog

Every release gets one short entry with the same three parts: what I made, what was harder than expected, and what I left rough on purpose.

| Version | Entry |
| --- | --- |
| v0.1 | [First scene](devlog/v0.1.md) |
| v0.2 | [A room with a personality](devlog/v0.2.md) |

## Ideas for later

- A version slider, so visitors can scrub back through every release of the scene.
- A "ship it" moment where the work goes out the window before it is perfect.
- Ambient sound: keyboard, rain, city hum.
- Smoother in-between frames for the character.
