# CyVerse Timelapse Image Series - Structured for AstroBotany

Plant growth timelapses extracted from CyVerse Data Store, structured for import into the AstroBotany calibration database via GitHub folder integration.

## Quick Import

1. In AstroBotany app: **Contribute** → **Import images from a GitHub folder**
2. Paste: `https://github.com/dr-richard-barker/timelapse-image-series-structured`
3. Select series to import

Each series folder contains:
- **images/keyframe_001.jpg** — representative frame from timelapse
- **metadata.csv** — species, treatment, and videoUrl for full H.264 playback
- **timelapse.mp4** (optional) — full video file (large, hosted on Release)

## Series Overview

| Series | Frames | Species | Treatment |
|--------|--------|---------|-----------|
| FlashLapse_Straight_growth | 612 | *Arabidopsis thaliana* | Ground control |
| ABCD_1 | 469 | *Arabidopsis thaliana* | ABCD genotypes |
| Day1-5_BW_jpg | 216 | *Arabidopsis thaliana* | Day 1-5 B&W |
| FL_4_with_box_QRcode_v1 | 192 | *Arabidopsis thaliana* | QR Code setup |
| FL_1_ps | 191 | *Arabidopsis thaliana* | PS setup |
| Gravatron_FlashLapse_DEMO | 200 | *Arabidopsis thaliana* | Gravatron demo |
| Brachy_Enhanced_* (5 series) | 83-84 each | *Brachypodium distachyon* | Enhanced imaging |

## Video Playback

Full timelapse videos (30 fps, H.264, all-intra keyframes) are hosted on GitHub Release:
- **Release**: https://github.com/dr-richard-barker/timelapse-image-series/releases/tag/v1.0
- **Total size**: ~585 MB
- **Format**: MP4, frame-accurate seeking

The app's **VideoPlayer** component renders automatically when entries have a `videoUrl` field pointing to these MP4 files.

## Data Source

Original image series extracted from CyVerse Data Store:
- **Path**: `/iplant/home/dr_richard_barker/`
- **Access**: Authenticated iRODS (gocmd)
- **Processing**: JPEG frame extraction, H.264 encoding, Frictionless metadata

## Architecture

```
timelapse-image-series-structured/  (this repo)
├── Series folders (one per timelapse)
│   ├── images/
│   │   └── keyframe_001.jpg         ← representative frame for app display
│   └── metadata.csv                 ← species, treatment, videoUrl
│
└── timelapse-image-series/          (Release repo)
    ├── Release v1.0/
    │   └── {series}-timelapse.mp4   ← full videos for playback
    └── catalog.json                 ← complete metadata catalog
```

---

**Status**: Ready for AstroBotany import via GitHub folder integration.
