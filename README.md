# q-rv.github.io

Static redirect site.

## Goals
- Keep old `q-rv.github.io` links working after the move to rvonai.com and q78717.github.io.

## Features
- Front page forwards to rvonai.com; every other path forwards to the same path on q78717.github.io.

## Status
Live on GitHub Pages (2026-12-20). Nothing open.

- `index.html`: the front page forwards to [rvonai.com](https://rvonai.com/).
- `404.html`: every other address forwards to the same path, query and hash on [q78717.github.io](https://q78717.github.io/), so old deep links keep working.
- `.nojekyll`: Disables Jekyll processing on GitHub Pages.
