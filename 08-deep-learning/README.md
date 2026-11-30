# 08 — Deep Learning

## RTX 50-series / Blackwell GPU setup

Official TensorFlow wheels do not include `sm_120` kernels. This project uses a
community build with native Blackwell support:

https://github.com/Syraxius/TensorflowDockerBuilder/releases/tag/v2.21.0-sm120-cuda128-py310-py313

```bash
mkdir -p .wheels
curl -L -o .wheels/tensorflow-2.21.0+selfbuild-cp312-cp312-linux_x86_64.whl \
  "https://github.com/Syraxius/TensorflowDockerBuilder/releases/download/v2.21.0-sm120-cuda128-py310-py313/tensorflow-2.21.0%2Bselfbuild-cp312-cp312-linux_x86_64.whl"

uv sync
uv pip uninstall tensorflow
uv pip install './.wheels/tensorflow-2.21.0+selfbuild-cp312-cp312-linux_x86_64.whl[and-cuda]'
```

Verify:

```bash
.venv/bin/python -c "import tensorflow as tf; print(tf.__version__); print(tf.sysconfig.get_build_info()['cuda_compute_capabilities']); print(tf.config.list_physical_devices('GPU'))"
```

Expect `sm_120` / `compute_120` in the compute capabilities list.
