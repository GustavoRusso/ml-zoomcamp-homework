# Pin Bookworm: default python:3.12 is Debian Trixie, whose apt (sqv)
# rejects NVIDIA's SHA1-signed CUDA repo keys after 2026-02-01.
FROM mcr.microsoft.com/devcontainers/python:3.12-bookworm

# CUDA shared libraries come from the nvidia-cuda Dev Container feature
# (see devcontainer.json). GPU access requires the host NVIDIA driver +
# NVIDIA Container Toolkit, plus runArgs: ["--gpus", "all"].

COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /usr/local/bin/
