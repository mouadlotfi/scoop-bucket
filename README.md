# scoop-bucket

Personal Scoop bucket for [FreeTube Downloads](https://github.com/mouadlotfi/FreeTube): FreeTube with video downloads and an offline Downloads library.

## Install

```powershell
scoop bucket add freetube-dl https://github.com/mouadlotfi/scoop-bucket
scoop install yt-dlp ffmpeg
scoop install freetube-dl/freetube-downloads
```

`yt-dlp` and `ffmpeg` are required by the download feature and come from Scoop's `main` bucket. Keep the extractor current with `scoop update yt-dlp ffmpeg`.

The manifest is updated automatically by the fork's Windows Release workflow after each release; run `scoop update freetube-downloads` to pick up a new version.

## Notes

- Windows x64 only for now.
- Builds are unsigned, so SmartScreen may warn on first launch.
- Uses the same `%APPDATA%\FreeTube` data directory as upstream FreeTube.
