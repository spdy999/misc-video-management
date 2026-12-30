# video-management

Workspace for downloading and converting videos (e.g. YouTube) for local use — wallpaper apps, media players, etc.

## Tools used
- `yt-dlp` — downloads video/audio streams from YouTube and other sites.
- `ffmpeg` — merges yt-dlp streams and transcodes between codecs.
- `VLC` — plays formats macOS/QuickTime can't (VP9, AV1) without any conversion.

## Key facts learned
- YouTube's 4K (2160p) streams are typically VP9-only (webm) — there is often no native H.264 stream at that resolution. QuickTime and most native macOS apps (including BlinkAway) cannot decode VP9/AV1, only H.264/HEVC.
- To get a QuickTime/BlinkAway-compatible 4K file, download the best VP9 4K stream via yt-dlp, then transcode to H.264 with ffmpeg using the hardware encoder (`h264_videotoolbox`) for speed.
- If VP9/AV1 playback is all that's needed (no compatibility requirement), just use VLC — no transcoding required.
- yt-dlp can fail partway through a high-res download with `HTTP Error 403: Forbidden` (a stale/expired signed URL). Fix: delete the `.part` file and retry with `--extractor-args "youtube:player_client=default"`.
- Before transcoding, always check the source duration with `ffprobe` — some "wallpaper" uploads are an hour+ long, so transcoding the whole thing at high bitrate wastes huge time/disk. Use `-t <seconds>` on the ffmpeg command to trim while transcoding.
- To further trim an already-transcoded H.264 file (e.g. 3min → 1min → 20sec), use `ffmpeg -i in.mp4 -t <seconds> -c copy out.mp4` — stream copy is instant since it just re-muxes, no re-encoding needed.

## Common commands

Download best available video+audio (may be VP9, up to 4K):
```
yt-dlp -f "bestvideo[height<=2160]+bestaudio/best[height<=2160]" --merge-output-format mp4 "<url>"
```

Check available formats/resolutions before downloading:
```
yt-dlp -F "<url>"
```

Transcode a VP9/webm file to H.264/AAC (QuickTime-compatible), keeping resolution:
```
ffmpeg -i input.mp4 -c:v h264_videotoolbox -profile:v high -b:v 25M -tag:v avc1 -pix_fmt yuv420p -c:a aac -b:a 192k output_h264.mp4
```

## Files in this directory
- `*.mp4` (no suffix) — original yt-dlp download, may contain VP9 video (not QuickTime-compatible).
- `* [H264].mp4` — transcoded, QuickTime/BlinkAway-compatible version.
- `* [H264] [<N>min|<N>sec].mp4` — H264 version trimmed to a shorter duration.

## Skills
- `download-convert` (`.claude/skills/download-convert/SKILL.md`) — automates download + format check + H.264 transcode + optional trim in one workflow.
