## Example output
![netinfo screenshot](assets/photo.png)

## Dependencies
- Linux only (Windows support planned)
- `iw` package required for full Wi-Fi details (SSID, bitrate) — falls back to limited `/proc/net/wireless` data without it
- Ookla Speedtest CLI (optional) for accurate speed test — falls back to HTTP download test via Cloudflare if not installed

## Known issues / TODO
- [ ] Windows support via WLAN API
- [ ] Verify Cloudflare HTTP fallback works reliably
- [ ] Error handling for missing `iw`
