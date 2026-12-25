# PG4E media tree

Binary media for [PostgreSQL for Everybody](https://www.pg4e.com).
This folder lives at `/Users/csev/Desktop/teach/pg4e-media`.

Course site: `/Users/csev/htdocs/pg4e`  
`lessons.json` currently names YouTube ids. Local `media` paths, when added,
should be relative to this directory.

This tree currently holds the Architecture and Deno chapters:

```text
pg4e-media/
  07-Architecture/
  09-Deno/
  captions/           # vtt/srt/txt next to the same relative path
  whisper/            # vocabulary, replacements, and the cleanup prompt
  media.yaml
  media.env
  README.md
```

Retired masters live in `../media-archive/pg4e-archive/`.

`captions/` holds the transcript next to the same relative path (`.vtt`, `.srt`,
and `.txt`). `whisper/` holds the vocabulary and replacement files. Titles and
descriptions live in `media.yaml`.

Source `media.env` in this folder before running `tv`.

`lessons.json` still names `09-Deno/05-Deno-Model.mov`. The live file here is
`09-Deno/05-Deno-Model.m4v`. `11-2025-07-07-Deno-Install.mov` and
`12-2025-07-09-Deno-Kvadmin.mov` are in this folder and are not yet listed in
`lessons.json`.
