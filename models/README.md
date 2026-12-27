# Models hosted for Upscayl Pro

- `pan-x4.onnx` — PAN x4 (Pixel Attention Network) super-resolution model.
  - Origin: https://huggingface.co/eugenesiow/pan (`pytorch_model_4x.pt`, commit 7ab74c7), original algorithm by Zhao et al., "Efficient Image Super-Resolution Using Pixel Attention" (https://github.com/zhaohengyuan1/PAN).
  - License: Apache-2.0 (see LICENSE-APACHE-2.0.txt).
  - Converted to ONNX (opset 17, dynamic H/W) from the PyTorch weights with `super-image` + PyTorch, no weight changes.
  - SHA-256: see `models.sha256`.
