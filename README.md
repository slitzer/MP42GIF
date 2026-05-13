# MP4 to GIF Web App

A small Docker-hosted web app for converting MP4/WebM/MOV clips into high-quality GIF files.

It uses FFmpeg with `palettegen` and `paletteuse`, which gives much better GIF quality than a straight `ffmpeg output.gif` conversion.

## Features

- Dark options-style UI similar to the supplied screenshot
- Upload video file
- Output codec fixed to GIF
- Resolution presets or custom resolution
- Aspect ratio options: no change, 16:9, 4:3, 1:1, 9:16, 21:9
- Fit options:
  - `scale` = stretch to exact dimensions
  - `max` = fit inside dimensions without padding
  - `crop` = fill dimensions and crop excess
  - `pad` = keep aspect ratio and add padding/bars
- FPS control
- Trim start/end
- Dither options
- High-quality palette-based conversion

## Run with Docker Compose

```bash
docker compose up -d --build
```

Open:

```text
http://YOUR-SERVER-IP:8787
```

Health check:

```text
http://YOUR-SERVER-IP:8787/health
```

## Nginx Proxy Manager

Create a proxy host pointing to:

```text
Scheme: http
Forward Hostname/IP: <docker-host-ip>
Forward Port: 8787
```

Enable Websockets is not required.

If you expect large uploads, increase the proxy body size under Advanced:

```nginx
client_max_body_size 500M;
proxy_read_timeout 900;
proxy_send_timeout 900;
```

## Upload and conversion limits

The defaults are set in `docker-compose.yml`:

```yaml
environment:
  MAX_UPLOAD_MB: "500"
  CONVERT_TIMEOUT_SECONDS: "900"
```

GIF files get very large very quickly. A 10-second 1080p GIF can be obnoxiously huge. For best results, trim short, keep FPS around 12–20, and resize where possible.

## Output files

Generated GIFs are stored here on the host:

```text
./data/outputs
```

Uploaded source videos are deleted after conversion so the app does not hoard MP4s.

## Optional cleanup cron

If you want to delete GIFs older than 7 days:

```bash
find /path/to/mp4-to-gif-webapp/data/outputs -type f -name '*.gif' -mtime +7 -delete
```
