# dot scenes

Small living places drawn entirely in code and shown as dithered dots. Each scene is one HTML file:
no images, no libraries, no build step. Open it in a browser.

**Live: https://chasebuilds.github.io/dot-scenes/**

## Creek Cabin

A log cabin by a creek in the hills. One loop is four seasons of 16 seconds, each with its own day and night.

![Creek Cabin in spring rain, summer, autumn, winter, a summer night and a winter night](docs/creek-cabin-seasons.png)

- **Spring:** blossoms in the tree and on the hills, a passing rain shower, falling petals.
- **Summer:** flowers in the grass, sun sparkles on the creek, a fish that jumps, fireflies after dark.
- **Autumn:** the hills turn orange, gold and red. Leaves fall, and the ones that land on the creek float off and leave ripples.
- **Winter:** the tree goes bare, snow falls and settles on the roof and ground, the creek freezes.
- **Every night:** stars, a crescent moon, lit cabin windows. Chimney smoke drifts with the wind.

Controls: tap or right arrow for the next season, Space to pause, N to jump to night.
`creek-cabin.html?t=35` starts the loop at 35 seconds.

## How it works

1. Every frame the scene is painted into a 192 x 108 buffer: sky, mountain ridge, forested hills, meadow,
   creek and near bank come from sine waves and value noise; the tree, cabin and path are drawn on top;
   then smoke, leaves, petals, snow, rain and ripples.
2. Seasons are four color sets blended by weight, so each change fades in over the night.
3. Daylight multiplies everything that is not sky; stars, moon, sun, windows, water sparkles and
   fireflies are added after, so they glow in the dark.
4. A 4 x 4 Bayer pattern cuts the colors down to 6 levels per channel, and each pixel is drawn as a round dot.
5. A blurred copy is screened over the top for a soft glow.

To make a new scene, copy a file and keep steps 3 to 5: only the painting in step 1 changes.

## License

MIT.
