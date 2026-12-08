## Example output
![netinfo screenshot](assets/photo.png)

## Architecture

![Architecture diagram](assets/architecture.png)

## Dependencies
- Linux only (Windows support planned)
- `g++` with C++17 support (to compile) and `git` (to clone)
- `iw` package required for full Wi-Fi details (SSID, bitrate) — falls back to limited `/proc/net/wireless` data without it
- Ookla Speedtest CLI (optional) for accurate speed test — falls back to HTTP download test via Cloudflare if not installed

Install on your distro:

```bash
# Debian / Ubuntu / Mint
sudo apt install g++ git iw

# Arch / Manjaro
sudo pacman -S gcc git iw

# Fedora
sudo dnf install gcc-c++ git iw

# Gentoo
sudo emerge sys-devel/gcc dev-vcs/git net-wireless/iw
```

## Build & Run

```bash
git clone https://github.com/KairoTheGoat/Wifi-info-tool.git
cd Wifi-info-tool
g++ -std=c++17 -O2 netinfo.cpp -o netinfo
./netinfo
```

Optional, to run it from anywhere:

```bash
sudo install -m 755 netinfo /usr/local/bin/netinfo
netinfo
```

## Troubleshooting
- Wi-Fi section has no SSID or bitrate: install `iw`
- Speed test fails: check your connection to Cloudflare, or install the Ookla CLI
- `Permission denied` when running: `chmod +x netinfo`

## Known issues / TODO
- [ ] Windows support via WLAN API
- [ ] Verify Cloudflare HTTP fallback works reliably
- [x] Error handling for missing `iw`
- [ ] `--interface` flag to pick a specific adapter
- [ ] `--json` output for scripting
- [ ] IPv6 support for latency and route checks
- [ ] CMake/Makefile and a tagged release with a prebuilt binary
