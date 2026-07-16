# Website Image Extractor

Find images from a web page URL or pasted HTML.

This standalone project was split out from the FlipGear Studios site so it can have its own public repository, README, issue history, releases, screenshots, and deployment workflow.

## Current Form

- Static HTML app
- Runs directly in the browser
- No login required
- No backend required for the current static version

## Local Use

Open index.html directly in a browser, or serve this folder with any static server.

Example:

`powershell
python -m http.server 8091 --bind 127.0.0.1
`

Then open:

`	ext
http://127.0.0.1:8091/
`

## Publishing Notes

This repository is published as readable source for the matching FlipGear Studios web tool. No license file is included by default.
