## Example output
![netinfo screenshot](assets/photo.png)

## Architecture

![Architecture diagram](assets/architecture.png)

## Dependencies
- Linux only (Windows support planned)
- `iw` package required for full Wi-Fi details (SSID, bitrate) — falls back to limited `/proc/net/wireless` data without it
- Ookla Speedtest CLI (optional) for accurate speed test — falls back to HTTP download test via Cloudflare if not installed

## Known issues / TODO
- [ ] Windows support via WLAN API
- [ ] Verify Cloudflare HTTP fallback works reliably
- [x] Error handling for missing `iw`
- [ ] `--interface` flag to pick a specific adapter
- [ ] `--json` output for scripting
- [ ] IPv6 support for latency and route checks
- [ ] CMake/Makefile and a tagged release with a prebuilt binary
