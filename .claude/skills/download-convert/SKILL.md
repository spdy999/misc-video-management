---
name: download-convert
description: Download a video (YouTube etc.) with yt-dlp and transcode it to a QuickTime/BlinkAway-compatible H.264 file, optionally trimmed to a given duration
allowed-tools: Bash, Read
---

When invoked with a URL (and optionally a max duration like "3 min" or "180s"):

1. **Check formats first** (don't skip — determines whether transcoding is even needed):
   ```bash
   yt-dlp -F "<url>"
   ```
   If the desired resolution only has a `vp9`/`webm` video-only stream (no native H.264), a transcode step will be required for QuickTime/BlinkAway compatibility.

2. **Download** best video+audio up to 2160p, merged to mp4:
   ```bash
   yt-dlp -f "bestvideo[height<=2160]+bestaudio/best[height<=2160]" --merge-output-format mp4 "<url>"
   ```
   - If this fails partway with `HTTP Error 403: Forbidden` (expired/stale signed URL — common on high-res streams), delete the partial `.part` file and retry with an explicit player client:
     ```bash
     rm -f *.part
     yt-dlp -f "bestvideo[height<=2160]+bestaudio/best[height<=2160]" --merge-output-format mp4 \
       --extractor-args "youtube:player_client=default" "<url>"
     ```

3. **Check duration and codec** of the downloaded file before transcoding — large/long source videos at high bitrate take a long time and produce huge output, so confirm expectations first:
   ```bash
   ffprobe -v error -show_entries format=duration -show_entries stream=codec_name,width,height -of default=noprint_wrappers=1 "<downloaded file>"
   ```

4. **Transcode to H.264** (QuickTime/BlinkAway-compatible) using the hardware encoder. If the user asked for a trimmed duration, add `-t <seconds>` — this also makes the transcode much faster since ffmpeg stops encoding after that point:
   ```bash
   ffmpeg -i "<input>.mp4" [-t <seconds>] -c:v h264_videotoolbox -profile:v high -b:v 25M -tag:v avc1 -pix_fmt yuv420p -c:a aac -b:a 192k "<input> [H264].mp4"
   ```
   Name the output following the project convention: append ` [H264]` (and ` [<N>min]` if trimmed) before `.mp4`.

5. Confirm the result with `ffprobe` (codec should now be `h264`, duration should match any trim requested) and report the final file size/path.

Skip the transcode step entirely (just download) if the user only needs VP9/AV1 playback in VLC — no compatibility requirement.
