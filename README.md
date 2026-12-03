<p align="center">
  <a href="https://github.com/w8bdcr-official/W8BDCR-IPScanner"><img src="assets/logo.png" width="120" alt="W8BDCR Logo" /></a>
</p>

<h1 align="center">W8BDCR IP Scanner</h1>

<p align="center">Scan any IP range for open ports on Termux — fast, simple, and free.</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-0d9488.svg" alt="License: MIT" /></a>
  <a href="#"><img src="https://img.shields.io/badge/Termux-Ready-0d9488.svg" alt="Termux Ready" /></a>
  <a href="#"><img src="https://img.shields.io/badge/Python-3-0d9488.svg" alt="Python 3" /></a>
</p>

## What it does

W8BDCR IP Scanner scans an IP range for open ports (80 and 8080) using 100 threads, so a whole range finishes in seconds. It shows your public IP, your country, and the total scan time in a clean banner.

## Quick Start

```bash
termux-setup-storage
pkg update -y
pkg install git python -y
```

```bash
git clone https://github.com/w8bdcr-official/W8BDCR-IPScanner
cd W8BDCR-IPScanner
pip install -r requirements.txt
```

```bash
python W8IPScannerPro.py
```

Enter the password `W8BDCR`, then type the start and end IP of the range you want to scan.

## Single Line Install

```bash
termux-setup-storage && pkg update -y && pkg install git python -y && git clone https://github.com/w8bdcr-official/W8BDCR-IPScanner && cd W8BDCR-IPScanner && pip install -r requirements.txt && python W8IPScannerPro.py
```

## Requirements

- Termux on Android
- Python 3
- Internet connection

## Support

- Telegram — https://t.me/W8BDCR
- GitHub — https://github.com/w8bdcr-official

## License

W8BDCR IP Scanner is [MIT licensed](LICENSE).

## 📊 Stars

[![Star History](https://api.star-history.com/svg?repos=w8bdcr-official/W8BDCR-IPScanner&type=Date)](https://www.star-history.com/?repos=w8bdcr-official%2FW8BDCR-IPScanner&type=date)

Star history chart for this repo — it fills in as people star it.

## 🌍 StarMapper

[![StarMapper](https://starmapper.bruniaux.com/api/map-image/w8bdcr-official/W8BDCR-IPScanner)](https://starmapper.bruniaux.com/w8bdcr-official/W8BDCR-IPScanner)

*W8BDCR's own StarMapper map — dots appear on the world map as people from around the world star this repo. The map is empty until the repo has stars.*
