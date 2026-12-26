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
  captions/                 # published vtt/srt/txt
  caption-sources/whisper/  # raw Whisper sources
  caption-sources/ollama/   # Ollama-cleaned sources
  whisper/                  # vocabulary, replacements, and the cleanup prompt
  media.yaml
  media.env
  README.md
```

Retired masters live in `../media-archive/pg4e-archive/`.

`captions/` holds the published transcript next to the same relative path
(`.vtt`, `.srt`, and `.txt`). `caption-sources/` holds generated captions
before they are published. `whisper/` holds the vocabulary, replacement
files, and the Ollama cleanup prompt. Titles and descriptions live in
`media.yaml`. `caption_precedence` is `rev, kaltura, ollama, whisper`.

Source `media.env` in this folder before running `tv`. Ollama cleanup is
enabled: `OLLAMA_MODEL=qwen3-coder:30b` and
`whisper/pg4e-caption-prompt.txt`.

```bash
source ./media.env
tv captions whisper --apply
tv captions ollama --apply
tv captions adopt --apply --force
tv describe --apply
```

Published captions stay until adopt is given `--force`, because these
files were published before `caption-sources/` existed.

`lessons.json` still names `09-Deno/05-Deno-Model.mov`. The live file here is
`09-Deno/05-Deno-Model.m4v`. `11-2025-07-07-Deno-Install.mov` and
`12-2025-07-09-Deno-Kvadmin.mov` are in this folder and are not yet listed in
`lessons.json`.
