# Godot Educational 3D Video Production

Create high-quality educational 3D videos using Godot 4.x Movie Maker Mode with non-real-time rendering for perfect frame pacing, regardless of hardware limitations.

## Key Features

- **Non-Real-Time Rendering**: Perfect frames without performance constraints
- **Perfect Audio/Video Sync**: Professional-quality output
- **High Resolution**: Render beyond screen resolution
- **Use Cases**: Math, science, engineering, programming visualizations

## Quick Setup

**Requirements**: Godot 4.3+, FFmpeg (optional), adequate storage

1. Import project in Godot
2. Configure `Project > Project Settings > Editor > Movie Writer`:
   - Movie File: `res://export/avi/output.avi`
   - FPS: `60`, Quality: `0.85`, Mix Rate: `48000`
3. Press F5 to render

## Export Options

**MJPEG (AVI)**: Fast previews, quality 0.75-0.95
**PNG Sequence**: Final renders, convert with FFmpeg to MP4

## Production Workflow

1. **Plan**: Define objectives, storyboard, script narration, identify assets
2. **Scene Setup**: Use template, configure camera (70° FOV), 3-point lighting (key/fill/rim)
3. **Animate**: Use AnimationPlayer for transformations, camera paths, materials; add audio (48kHz WAV)
4. **Test**: Preview with MJPEG (quality 0.75), iterate
5. **Final Render**: PNG sequence, max quality (MSAA 8x, SSAO, SDFGI)
6. **Post-Process**: Convert PNG to MP4 with FFmpeg

## FFmpeg Conversion

**Install**: `sudo apt install ffmpeg` (Linux), `brew install ffmpeg` (macOS), or download from ffmpeg.org

**High Quality H.264** (recommended):
```bash
ffmpeg -framerate 60 -i frame_%04d.png -i audio.wav \
  -c:v libx264 -preset slow -crf 18 -c:a aac -b:a 192k output.mp4
```

**CRF**: 18-20 (excellent), 21-23 (high), 24-28 (good) | **Preset**: slow (best), medium, fast

## Best Practices

**Camera**: Smooth/slow movements, Path3D for complex shots, clear framing
**Lighting**: 3-point setup (Key 1.0/45°, Fill 0.4/opposite, Rim 0.6/behind)
**Animation**: Slower for complex concepts, easing functions, sync with narration
**Visual**: High contrast, simple backgrounds, Label3D annotations, colorblind-friendly
**Quality**: Maximize MSAA 8x, SSAO, SDFGI, 4K textures (no performance limits)
**Audio**: 48kHz WAV, record separately, clear narration, low background music (-8 to -12 dB)

## Project Settings

**Movie Writer**: FPS 60, Quality 0.85, Mix Rate 48000
**Rendering**: MSAA 8x, FXAA, SSAO High, Anisotropic 16x, SDFGI enabled
**Display**: 1920x1080 (or 3840x2160 for 4K)

## Project Structure

```

gvideo/
├── assets/ # All project assets
│ ├── models/ # 3D models organized by topic
│ ├── materials/ # PBR and stylized materials
│ ├── textures/ # Texture files
│ ├── audio/ # Narration, music, SFX
│ ├── fonts/ # Fonts for 3D labels
│ └── hdri/ # HDRI environment maps
│
├── scenes/ # Scene files organized by topic
│ ├── templates/ # Reusable scene templates
│ ├── math/ # Math topics
│ ├── science/ # Science topics
│ └── engineering/ # Engineering topics
│
├── scripts/ # GDScript files
│ ├── animations/ # Animation controllers
│ ├── camera_controllers/
│ └── utils/ # Utility functions
│
├── export/ # Rendered output (not in git)
│ ├── avi/ # MJPEG preview renders
│ ├── final/ # Final MP4 videos
│ └── previews/ # Quick test renders
│
└── docs/ # Additional documentation
├── tutorials/ # Step-by-step guides
└── troubleshooting.md

```

## Resources

**Docs**: [Godot Movie Maker](https://docs.godotengine.org/en/stable/tutorials/animation/creating_movies.html)
**Assets**: [Poly Haven](https://polyhaven.com/) (CC0), [Quaternius](https://quaternius.com/) (CC0)
**Tools**: FFmpeg, Blender, Audacity, DaVinci Resolve

---

**License**: Provided as-is for educational purposes. Track asset licenses in `ASSET_SOURCES.md`.
