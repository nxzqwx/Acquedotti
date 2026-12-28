# Acquedotti

![The pond at the end of the day, the sun going down behind a lone arch](media/pond_evening.jpg)

A quiet place to sit: the Parco degli Acquedotti in Rome, at the end of March, at whatever time it is on your own clock. There is a bench, a path under the pines, a Roman aqueduct, and a stone with water running over it that you can lay your hand on. There is nothing to win.

It is a small technical demo, made in Godot 4.7.

### [⬇ Download for Windows](https://github.com/nxzqwx/Acquedotti/releases/latest/download/Acquedotti-windows.zip) (845 MB)

1. Unpack the whole zip.
2. Start `Acquedotti.exe`. Keep `Acquedotti.pck` beside it.

Nothing is installed. The program is not signed, so Windows may ask before the first start: choose **More info**, then **Run anyway**.

| Three hours pass, twice | The hand on the water stone |
|---|---|
| ![The light over the arches goes from afternoon to evening to moonlight](media/hours.webp) | ![A hand wanders over smooth wet stone beside running water](media/hand.webp) |

## The park

| | |
|---|---|
| ![The great aqueduct at sunrise over a meadow with poppies](media/aqueduct_sunrise.jpg) | ![The road under the umbrella pines in the evening light](media/pine_road.jpg) |
| ![Low sun through the big arch](media/arch_evening.jpg) | ![Fireflies over the pond at night](media/pond_night.jpg) |

It opens at your own time of day. Press **T** and three hours pass; hold it and the hours run on. Sunrise is at about 6:44 and sunset at 19:44. Starlings gather before dusk, fireflies come out late, and now and then it rains for a minute while the sun shines.

## What there is to find

| | | |
|---|---|---|
| ![A hand on the water stone](media/scene_stone.jpg) **The water stone**, at the foot of the aqueduct, where the path ends. The mouse leads the hand, and the music follows it. | ![Stroking a tabby cat on a bench](media/scene_cat.jpg) **The cat**, on the second bench. She likes to be stroked along the back, and most of all on the head. | ![Fingertips making rings in the pond](media/scene_pond.jpg) **The pond**, behind the bench to the left. Sit on the bank, or put your fingers in the water. |
| ![A hand on carved Roman letters](media/scene_letters.jpg) **The letters**, among the fallen drums at the lone ruins, behind the bench to the right. | ![Sunset behind the far arches](media/scene_evening.jpg) **The evening**. Sit on the fallen stone before the big arch and press E again. | ![A swallowtail sitting on a hand](media/scene_butterfly.jpg) **The butterfly**. It waits at the umbrella pine once you have finished the other five. |

Press **Tab** to see the places and travel to one, then **E** to begin. A finished moment turns grey and stays saved.

## Controls

| Key | |
|---|---|
| W A S D, Shift | walk, walk faster |
| Mouse | look around; while the hand is on something, lead it |
| E or left click | sit, touch, use |
| hold Q or right mouse | look at the watch |
| T, hold T | three hours pass, the hours run on |
| P | photo: lens, aperture, tilt, postcard. Saved in `Pictures/Acquedotti` |
| Tab | places to visit |
| F2 | behind the scenes: clock, weather, places, and each stem of the music alone |
| F3 | what the picture costs |
| Esc | pause, quality, framing, view, footsteps, "Let the park show itself" |

A gamepad works for walking, looking, touching, the watch and the hours.

## What it needs

- Windows 10 or 11, 64 bit
- a graphics card with Vulkan
- about 1.2 GB of disk space

The first start measures your graphics card once and proposes a preset. If the picture is not smooth: **Esc**, Quality, Balanced or Performance.

| | drawn at | shadow map | short grass | ms on the graphics card |
|---|---|---|---|---|
| Performance | 67 %, enlarged by FSR 2 | 4096 | 60 % | 6.7 |
| Balanced | 100 % | 4096 | 80 % | 9.0 |
| High | 125 % | 8192 | all | 10.6 |
| Ultra | 150 % | 8192 | all | 12.6 |

Measured from the bench in the morning at 2560 x 1440 on an RTX 5080. Other views cost more, up to about 25 ms on Ultra.

**It has only been tested on the computer it was made on.** There are no measured minimum requirements, no results for AMD or Intel graphics or for laptops, and no Linux or macOS build. If it runs or does not run on yours, an [issue](https://github.com/nxzqwx/Acquedotti/issues) with your graphics card would help.

## What is behind the picture

- **A hand without recorded poses.** In every frame the palm, and then each finger, is solved against the distance to the stone, the coat of the cat or the carved letters, so skin meets the surface wherever you lead it.
- **Water that is computed.** The water on the stone is a simulation of 512 x 288 water columns on the graphics card, and the light falling through it is traced from the same surface.
- **A calculated sky.** Light scattered in air, haze and ozone for every height of the sun, with the 200 brightest stars where they really are.
- **Music that listens.** While the hand is on the stone, seven stems run in step and open and close with its movement.

## About this repository

It holds the game to play, not its source: the program is under [Releases](https://github.com/nxzqwx/Acquedotti/releases), and this page shows what it is. All pictures here were taken in the running game.

To remove the game, delete its folder. Settings and progress are in `%APPDATA%\Godot\app_userdata\Acquedotti`.

What was not made for this game, including the parts made with generative AI, is listed in [THIRD_PARTY.md](THIRD_PARTY.md). No open-source licence is given for the game's own code and artwork.
