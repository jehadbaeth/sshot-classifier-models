# sshot-classifier model assets

Model files for [sshot-classifier](https://github.com/jehadbaeth/sshot-classifier).
Hosted here (public) so the app can download them; the app repo is private.

## CLIP ViT-B/32 image encoder (TFLite, int8)

- Release tag `clip-vit-b32-laion-int8`, asset `clip_image_b32_int8w.tflite`
- Converted from open_clip `ViT-B-32` / `laion2b_s34b_b79k` via litert-torch
- int8 weight-only, 89.5 MB, cosine >= 0.998 vs PyTorch
- sha256 `c2745120a841d43db4768a948bab42f612ceedb8f379b73df558215449e4f034`

Weights derive from open_clip / LAION (open licenses).
