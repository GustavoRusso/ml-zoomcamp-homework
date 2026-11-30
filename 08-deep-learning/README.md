# 08 — Deep Learning

## RTX 50-series / Blackwell GPU setup

Official TensorFlow wheels do not include `sm_120` kernels. This project pins a
community build via `pyproject.toml` (`[tool.uv.sources]`).

1. Download the Python 3.12 wheel into `.wheels/`:

```bash
mkdir -p .wheels
curl -L -o .wheels/tensorflow-2.21.0+selfbuild-cp312-cp312-linux_x86_64.whl \
  "https://github.com/Syraxius/TensorflowDockerBuilder/releases/download/v2.21.0-sm120-cuda128-py310-py313/tensorflow-2.21.0%2Bselfbuild-cp312-cp312-linux_x86_64.whl"
```

2. Install / sync (keeps the community wheel; do not install stock `tensorflow` from PyPI):

```bash
uv sync
```

3. Verify:

```bash
.venv/bin/python -c "import tensorflow as tf; print(tf.__version__); print(tf.sysconfig.get_build_info()['cuda_compute_capabilities']); print(tf.config.list_physical_devices('GPU'))"
```

Expect version `2.21.0+selfbuild` and compute capabilities including `sm_120`.

Wheel source:
https://github.com/Syraxius/TensorflowDockerBuilder/releases/tag/v2.21.0-sm120-cuda128-py310-py313
