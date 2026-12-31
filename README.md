# Short hair

A head of short hair for Blender, strand by strand. Its length, volume, hairline and comb direction can be changed, and it fits any head shape.

![Dark short hair from the front, the side and the back](images/preview.jpg)

- **About 96,000 real strands** at Hero
- **Fits any head** made with Human body, and stays clear of the ears
- **Adjustable:** length, volume, hairline, comb direction, clumping and mess
- **CC0:** free for anything, with no credit needed

## How to use it

Add an empty hair object, give it the **Short hair** node group from `Short hair.blend`, and choose your body under Body. It sits on [Human body](https://github.com/StoryUniverseStudio/human-body) and does nothing without one.

Made and tested in Blender 5.3 with Cycles. Older versions haven't been tested. It's one part of [Human head](https://github.com/StoryUniverseStudio/human-head), which puts them all together.

## Settings

| Setting | What it does | Range |
|---|---|---|
| Body | The Human body to sit on |  |
| Detail | Hero for close-ups, Standard for a few metres away, Background for filling a scene | Hero, Standard, Background |
| Hairs | For each square centimetre at Hero. Real heads have about 150 to 250 | 0 to 300 |
| Length on top |  | 3 to 90 mm |
| Length at the sides |  | 2 to 50 mm |
| Volume | How far it stands off the head | 0 to 2 |
| Comb direction | On top. 0 is forwards, positive is towards the left of the person | -180° to 180° |
| Hairline | Moves the front up | -12 to 30 mm |
| Temples | How far the hair has gone back at the temples | 0 to 40 mm |
| Clumping |  | 0 to 1 |
| Messy |  | 0 to 2 |
| Hair width |  | 0.02 to 0.2 mm |
| Seed |  | 0 to 1000 |

**Material slots:** Hair.

## More looks

![Combed back, shaved, messy blond, and short blond hair](images/more.jpg)

## Limits

- It's one straight style, with no tight curls.
- The strands don't move with wind or motion.
- Strong light from the side gives dark hair a red-brown sheen.

## Where it comes from

It was made by eye, from general knowledge of how hair grows. The number of hairs is within the range for real heads.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Python that makes the file, rendered the pictures and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.1:** updated to the newest asset format. The Blender file is the same. The script that makes it is now in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring)
- **1.0.0:** first version
