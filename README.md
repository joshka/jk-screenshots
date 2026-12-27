# jk screenshots

This repository hosts screenshot and GIF assets for
[`joshka/jk`](https://github.com/joshka/jk).

Assets are served from:

<https://www.joshka.net/jk-screenshots/>

## README Assets

The jk README uses the files for its version, so old releases keep their own images:

- jk 0.4: `assets/jk-log-v4.gif` and `assets/jk-diff-v4.gif`, with stills in `assets/*-v4.png`
- jk 0.3: `assets/jk-log-v3.gif` and `assets/jk-diff-v3.gif`

## Rules

- Store generated screenshots, GIFs, and videos under `assets/`.
- Keep public web assets as normal Git blobs so GitHub Pages serves real media bytes.
- Do not copy these assets into the main `jk` repository.
- After publishing an asset, verify the served URL returns real media bytes rather than a Git LFS
  pointer file.
