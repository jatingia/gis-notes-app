# GIS Notes – download page

The public download page for GIS Notes (the desktop app: Notes, audio recording and the Code tab), served by Vercel
from `index.html`.

The Windows installer is not in this repo. It is attached to each [release](https://github.com/jatingia/gis-notes-app/releases),
and the page's Download buttons link to
`https://github.com/jatingia/gis-notes-app/releases/latest/download/GIS-Audio-Notes-Setup.exe`, which always
gives the newest release.

## Publishing a new version
1. In the app repo, raise `version` in `package.json` and run `npm run desktop:installer`.
2. Create a release here with the tag `v<version>` (e.g. `v1.0.1`) and attach three files from `release\`:
   `GIS-Audio-Notes-Setup.exe`, `GIS-Audio-Notes-Setup.exe.blockmap` and `latest.yml`.
3. Publish it (not as a draft or pre-release). The page link and the app's Settings → Updates both pick it up.
