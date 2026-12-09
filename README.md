# iicreate-social-assets

Finished iiCreate social posts, hosted here so scheduling tools can fetch each file from a public link.

## Layout

```
YYYY-MM-DD/      posting day (Eastern time)
  W11-01/        post ID from that week's Master Schedule
    video.mp4    the file that gets posted
```

Each file's public link follows this pattern:

```
https://raw.githubusercontent.com/imorrell/iicreate-social-assets/main/YYYY-MM-DD/POST-ID/video.mp4
```

## Rules

- Finished, approved posts only. No build scripts, project documents or raw call recordings.
- Everything here is public, including posts that haven't gone out yet.
- Keep files under 100 MB and don't use Git LFS (LFS files don't come through on the public link).
