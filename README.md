---
license: cc-by-4.0
task_categories:
- tabular-classification
- question-answering
language:
- en
- es
- fr
- de
pretty_name: Japanese Retro Console Video Signal RGB & SCART Europe Dataset
size_categories:
- n<1K
tags:
- retro-gaming
- rgb-scart
- ntsc-j
- crt
- upscaling
- hardware-specifications
---

# Japanese Retro Console Video Signal, RGB SCART & 60Hz Europe Dataset (CC BY 4.0)

Open technical reference dataset covering **22 Japanese NTSC-J retro consoles** and how to connect them safely to European CRT and modern 4K TVs (native RF channel 95/96 pitfalls, RGB SCART CSYNC vs Sync-on-Luma wiring, Component YPbPr 480p, VGA 31kHz, and OSSC/RetroTINK/RAD2X recommendations).

## Canonical Technical Guide & Companion Tools
- **Full Technical Guide & Engineering Matrix:** https://quedejapon.com/blogs/japanese-retro-gaming/japanese-retro-console-video-rgb-scart-60hz-europe-guide
- **Retro Console Power Supply & 230V Voltage Calculator (61 PSUs):** https://quedejapon.com/pages/retro-console-power-supply-guide

## Dataset Coverage
- **22** Japanese retro systems: Famicom (`HVC-001`), AV Famicom (`HVC-101`), Sharp Twin Famicom (`AN-500/505`), Super Famicom (`SHVC-001` & Jr), N64 JP, GameCube (`DOL-001` JP), Sega Mark III, Mega Drive 1 & 2, Sega Saturn, Dreamcast, PC Engine White/CoreGrafx & Duo/Duo-R, Neo Geo AES & CD, PS1, PS2 Fat & Slim, Wii JP, Original Xbox JP, and Game Boy Player (`DOL-017`).
- **4** complete technical translations in `data/`: English (`en`), Spanish (`es`), French (`fr`), and German (`de`) in both `.csv` and `.json`.

## Core Schema Fields
| Column | Description |
|---|---|
| `id` | Unique identifier |
| `console` | Console name |
| `model_code` | Official Japanese hardware model revision |
| `region` | Hardware video standard (`NTSC-J`) |
| `native_outputs` | Stock unmodded video output ports/signals |
| `rf_jp_warning` | Japanese Ch 95/96 RF incompatibility or cable pinout warnings |
| `rgb_scart_native` | Whether authentic RGB SCART is output natively |
| `sync_type` | Sync signal type (`CSYNC`, `Sync-on-Luma`, `YPbPr`, `VGA`) |
| `eu_crt_60hz_notes` | Practical guidance for European 60Hz SCART CRTs |
| `modern_tv_solution` | Best modern HDMI/upscaler path (RetroTINK / OSSC / GCVideo / RAD2X) |
| `recommended_cable` | Recommended shielded cable |
| `mod_required` | Whether an internal mod (e.g., NESRGB / N64RGB) is needed for RGB |
| `power_guide_link` | Direct link to matching 230V EU power supply entry |

## Citation (CC BY 4.0)
```bibtex
@dataset{quedejapon_video_rgb_eu_2026,
  author = {QUEDEJAPON Technical Team},
  title = {Japanese Retro Console Video Signal, RGB SCART & 60Hz Europe Dataset},
  year = {2026},
  publisher = {QuedeJapon},
  url = {https://quedejapon.com/blogs/japanese-retro-gaming/japanese-retro-console-video-rgb-scart-60hz-europe-guide},
  license = {CC-BY-4.0}
}
```
