# Collections and reading lists for MangaVibe

A [MangaVibe](https://github.com/ivokolarov0/manga-vibe) plugin to group series by hand, and to read books from
different series in an order of your own.

![The Collections page](manga_collections/shots/page.webp)

- **A collection** is a named group of series ("Monogatari", "Summer picks"). It shows like the library, with
  only its series. Add to one from a series' page, or pick several series in the library.
- **A reading list** is books in the order to read them: a crossover, or a franchise's reading order. Each book
  on a series' page has an **Add to reading list** button; drag them into order on the Collections page. A book
  opened from a list goes on to the list's next book, not the series'.

They're yours, or **Shared** with everyone, who can read a shared one but not change it. Nobody sees a series in
one that they can't see in the library.

The plugin's folder is `manga_collections`, since Python has a `collections` of its own; its id is `collections`.

## Install

It was part of MangaVibe before. **If you had it on, MangaVibe installs it by itself when it updates**, with
your settings and data.

Otherwise, in MangaVibe: **Settings → Plugins → Get more → Collections and reading lists → Install**. Or by hand: copy the
`manga_collections/` folder from the newest release's source zip into the `plugins` folder of your data folder, then
**Settings → Plugins → Reload plugins**.

A MangaVibe that still has it built in doesn't need this one.

**Updating:** MangaVibe offers a new version in **Settings → Plugins** when one is released.

**To publish a version:** raise `version` in `manga_collections/__init__.py`, push it, then create a release tagged
`v<version>` (e.g. `gh release create v1.1.0 --generate-notes`).

## Tests

With a MangaVibe checkout next to this repo (`../manga-vibe`, or set `MANGAVIBE_DIR`):

    ..\manga-vibe\.venv\Scripts\python -m pytest        (Windows)
    ../manga-vibe/.venv/bin/python -m pytest              (Linux/macOS)

## Licence

MIT.
