# DnD-Build-Content-Repo

Rules content for our own D&D character app, which downloads it from here. This is an unofficial fan project for **personal use only**. It is **not for commercial use**: nothing here is sold, and nothing here may be used to make money.

## Where the content comes from

The data was originally pulled from **[AuroraLegacy/elements](https://github.com/AuroraLegacy/elements)**, the community project that maintains content files for the Aurora character builder. We used it as our baseline, and its full history is kept in this repository so that its contributors keep their credit. Thank you to everyone who worked on it.

We have built on that baseline since:

- **Checks and corrections.** We have made several passes over the content to check that it is correct and up to date. So far that has included checking that every file loads without errors and correcting book titles and release dates. Checking the rules themselves is still in progress, so mistakes may remain.
- **Newer content.** We have added books that were not in the baseline:
  - Adventures in Faerûn
  - Arcana Unleashed
  - Arcana Unleashed: Deadfall
  - Astarion's Book of Hungers
  - D&D Beyond Drops (May to August 2026)
  - Eberron: Forge of the Artificer
  - Heroes of Faerûn
  - Heroes of the Borderlands
  - Lorwyn: First Light
  - Netheril's Fall
  - Ravenloft: The Horrors Within
  - World of Warcraft

Please report problems with this version here, not to Aurora Legacy.

## Using it

These files are meant for use with books you already own. They are not a replacement for the books, so please buy them and support the people who make them. Only access content in line with your local laws.

## Rights and credits

- Dungeons & Dragons, its settings and its rules text belong to Wizards of the Coast LLC.
- Warcraft and World of Warcraft, with their characters and settings, belong to Blizzard Entertainment, Inc.
- Content from other publishers, and all images, belong to their respective owners.

We claim no ownership of any of this material, and we grant no licence to it. This project is not affiliated with, endorsed by or sponsored by Wizards of the Coast, Blizzard Entertainment, Aurora Builder, Aurora Legacy or any other publisher.

If you own the rights to something here and have a concern, please [open an issue](https://github.com/XplosiveP3nguin/DnD-Build-Content-Repo/issues) and we will look into it promptly.

## How the files are organised

- `core`, `supplements`, `unearthed-arcana` and `collaborations` follow Aurora Legacy's layout.
- The books we added are in `supplements`, one folder each: `adventures-in-faerun`, `arcana-unleashed`, `arcana-unleashed-deadfall`, `astarions-book-of-hungers`, `dnd-beyond-drops`, `eberron-forge-of-the-artificer`, `heroes-of-faerun`, `heroes-of-the-borderlands`, `lorwyn-first-light`, `netherils-fall`, `ravenloft-the-horror-within` and `world-of-warcraft`. They need no index file, because the app downloads every `.xml` file in a book's folder when there is no index beside it.
- To bring in later changes from the baseline, merge the `master` branch of `https://github.com/AuroraLegacy/elements.git`.
