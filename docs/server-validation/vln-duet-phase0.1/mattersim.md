# MatterSim Validation

## Local Check

Search:

```text
find /mnt/disk/deorya -maxdepth 7 -iname '*Matterport*Simulator*' -o -name 'MatterSim*.so' 2>/dev/null
```

Result: no Matterport3DSimulator source directory and no `MatterSim*.so` found.

Import:

```text
MatterSim import failed: ModuleNotFoundError("No module named 'MatterSim'")
```

## Dataset

Matterport3D scans are present:

```text
/mnt/disk/deorya/data/datasets/Matterport3D/v1/scans
```

This satisfies the scan data availability side, but not the simulator build/import side.

## Build Requirements

Source consulted: official Matterport3DSimulator README, `https://github.com/peteanderson80/Matterport3DSimulator`.

The official README recommends Docker and says the simulator can be built outside Docker, but local dependencies are harder. It lists:

- NVIDIA GPU with driver.
- Docker and `nvidia-docker2` for the recommended path.
- Clone with `--recursive`.
- CMake build, commonly `cmake -DEGL_RENDERING=ON ..`.
- Rendering modes:
  - OpenGL GPU rendering with X server.
  - EGL off-screen GPU rendering.
  - OSMesa off-screen CPU rendering.
- Non-Docker requirements include C++11 compiler, CMake >= 3.10, OpenCV, OpenGL, GLM, Numpy.
- EGL backend needs epoxy.

## Server Capability Check

Available:

```text
cmake 3.22.1
g++ 11.4.0
/usr/bin/docker
```

Missing or blocked:

```text
nvidia-smi: cannot communicate with driver
nvidia-docker: not found
nvcc: not found
docker ps: permission denied on /var/run/docker.sock
opencv/opencv4 pkg-config: not found
epoxy pkg-config: not found
/usr/include/glm: not found
DISPLAY: empty
```

## Conclusion

MatterSim is required for VLN-DUET R2R eval because `map_nav_src/r2r/env.py` imports `MatterSim` at module import time.

Current server is not ready for a straightforward MatterSim build or runtime:

- Recommended Docker route is blocked by Docker daemon permission and missing `nvidia-docker`.
- EGL GPU route is blocked by broken NVIDIA driver visibility and missing epoxy dev metadata.
- OpenGL/X route is blocked by empty `DISPLAY`.
- Non-Docker native build is missing OpenCV/GLM/epoxy and likely requires system packages.

MatterSim should be handled as a separate environment task, preferably by fixing GPU/driver and using a controlled user-level or container build. Do not install system packages without admin approval.
