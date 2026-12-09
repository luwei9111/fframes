# Rendered Lottie Sample

This directory contains a six-second draft render from the repository's existing [`examples/lottie`](../../examples/lottie) project. The sample demonstrates animated vector artwork, scene transitions, portrait-video composition, and synthesized audio produced entirely by FFrames.

## Contents

- [`lottie-sample.mp4`](lottie-sample.mp4): 540×960 H.264 video at 60 frames per second with stereo AAC audio.
- [`review-sheet.png`](review-sheet.png): twelve-frame contact sheet spanning the rendered excerpt.
- [`quality-report.json`](quality-report.json): technical measurements and visual-review results.

## Reproduction Command

From the repository root:

```sh
cargo run --release -p lottie -- render 0s..6s -o samples/lottie-sample/lottie-sample.mp4 --draft
```

The first build downloads and compiles the Rust, Skia, and FFmpeg dependencies. Subsequent renders reuse the build cache.

## Cost

The sample used no paid generation service or external media-generation API. Its direct generation cost was $0, excluding the host computer's negligible electricity and any separate subscription cost for the development environment.

## Attribution

The source example and its included assets retain the licenses and attribution documented in [`examples/lottie/README.md`](../../examples/lottie/README.md).
