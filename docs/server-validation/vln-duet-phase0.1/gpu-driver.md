# GPU / Driver Diagnosis

## Commands

```text
nvidia-smi
which nvidia-smi
lsmod | grep nvidia || true
cat /proc/driver/nvidia/version || true
lspci | grep -i nvidia || true
python torch CUDA check
```

## Results

`nvidia-smi` exists:

```text
/usr/bin/nvidia-smi
```

But it fails:

```text
NVIDIA-SMI has failed because it couldn't communicate with the NVIDIA driver.
```

NVIDIA kernel modules are loaded:

```text
nvidia_uvm
nvidia_drm
nvidia_modeset
nvidia
```

Driver version file exists:

```text
NVRM version: NVIDIA UNIX Open Kernel Module for x86_64 570.124.04
```

PCI devices are visible:

```text
Six NVIDIA VGA compatible controllers were listed by lspci.
```

New `vlnduet` env:

```text
torch 1.7.1+cpu
cuda_available False
torch_cuda None
cuda tensor failed: AssertionError('Torch not compiled with CUDA enabled')
```

Existing FlyLoRA env:

```text
torch 2.4.0+cu121
cuda_available False
torch_cuda 12.1
```

## Conclusion

Current server state cannot run VLN-DUET `.cuda()` code. VLN-DUET model initialization directly calls `.cuda()` in `map_nav_src/r2r/agent.py`, so eval cannot run until GPU/driver access is fixed or the code is explicitly adapted for CPU. CPU adaptation was not attempted in this phase.
