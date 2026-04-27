# cv-apps
different concepts and applications of computer vision

## Install PyTorch (platform aware)

Use the helper script to install `torch` and `torchvision` with `uv`:

```bash
uv run python install_torch.py
```

- Linux: detects CUDA via `nvidia-smi` and installs `cu124`, `cu121`, `cu118`, or CPU wheels.
- macOS: installs default wheels (MPS-capable build where supported).
- Other platforms: installs CPU wheels.
