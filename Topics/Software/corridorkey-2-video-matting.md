# CorridorKey 2.0

**Category**: Software  
**Added**: 2026-12-04  
**Status**: Active  
**Tags**: video, vfx, chroma-key, pytorch, gpu

## Overview

CorridorKey 2.0 is a CUDA/PyTorch video matting system for green- and blue-screen keying, foreground extraction, and VFX compositing. It supports video and frame-sequence inputs, hint-assisted matting, HDR EXR output, and low-VRAM operation.

## Key Points

- **Flexible matting modes**: Runs without hints, with a first-frame matte, or with a full hint-video matte.
- **Production output options**: Produces alpha mattes, foreground previews, checker renders, cutouts, HDR EXR sequences, and configurable ffmpeg encodings.
- **Temporal processing**: Uses overlapping Hann windows and automatic VRAM-aware parameter selection.
- **Local model pipeline**: Combines C-RADIO, MoGe, and RVM foundation models with downloadable local weights.

## Problem/Motivation

Chroma-key and subject-matting workflows need both controlled artist direction and temporal continuity across shots. CorridorKey combines hint conditioning with streaming, memory-aware inference for local GPU workflows.

## Relevant Resources

- [CorridorKey 2.0 repository](https://github.com/nikopueringer/CorridorKey2.0) — Code, setup, inference, and license terms
- [CorridorKey website](https://corridorkey.com) — Official plugin and commercial software information
- Related topics: [[stable-diffusion-image-generation]], [[ltx-2-audio-video-generation]]

## Next Steps

- [ ] Benchmark on representative 1080p and 4K shots
- [ ] Evaluate hint quality and first-frame drift behavior
- [ ] Compare license and commercial-seat requirements with pipeline needs

## Notes

The project requires an NVIDIA GPU and CUDA-enabled PyTorch. Its code/model license is a noncommercial/open-share variant rather than a standard MIT/BSD license, with additional commercial-seat terms.

---

*See [[AGENTIC_NOTES.md]] for structuring conventions and [[Resources/Links.md]] for link repository.*
