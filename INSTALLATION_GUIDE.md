# DeepSeek-OCR Installation Guide

## Issue #207: flash-attn Installation Error

### Problem
When running `pip install flash-attn==2.7.3 --no-build-isolation`, you may encounter the following error:
```
OSError: CUDA_HOME environment variable is not set. Please set it to your CUDA install root.
```

This occurs even when CUDA is installed and PyTorch can detect it (`torch.cuda.is_available()` returns `True`).

### Root Cause
The `flash-attn` package requires compilation with CUDA, and it needs the `CUDA_HOME` environment variable to locate CUDA compiler tools (nvcc) and libraries. PyTorch detecting CUDA is not sufficient because:
1. PyTorch uses pre-compiled CUDA binaries
2. `flash-attn` needs to compile CUDA code during installation
3. The compilation process requires `nvcc` (NVIDIA CUDA Compiler) and CUDA development headers

### Solution

#### Step 1: Locate Your CUDA Installation

First, find where CUDA is installed on your system:

```bash
# Common CUDA installation paths:
# - /usr/local/cuda
# - /usr/local/cuda-11.8
# - /opt/cuda
# - Custom installation path

# Check if CUDA is in the default location
ls -la /usr/local/cuda

# Or search for nvcc
which nvcc

# Or find CUDA installations
find /usr/local -name "cuda*" -type d 2>/dev/null
```

#### Step 2: Set CUDA_HOME Environment Variable

Once you've located your CUDA installation, set the `CUDA_HOME` environment variable:

**Temporary (current session only):**
```bash
# Replace with your actual CUDA path
export CUDA_HOME=/usr/local/cuda-11.8
export PATH=$CUDA_HOME/bin:$PATH
export LD_LIBRARY_PATH=$CUDA_HOME/lib64:$LD_LIBRARY_PATH
```

**Permanent (recommended):**

Add to your `~/.bashrc` or `~/.bash_profile`:
```bash
echo 'export CUDA_HOME=/usr/local/cuda-11.8' >> ~/.bashrc
echo 'export PATH=$CUDA_HOME/bin:$PATH' >> ~/.bashrc
echo 'export LD_LIBRARY_PATH=$CUDA_HOME/lib64:$LD_LIBRARY_PATH' >> ~/.bashrc
source ~/.bashrc
```

Or for conda environment (recommended for project isolation):
```bash
conda activate deepseek-ocr
conda env config vars set CUDA_HOME=/usr/local/cuda-11.8
conda deactivate
conda activate deepseek-ocr
```

#### Step 3: Verify CUDA Setup

Before installing flash-attn, verify your CUDA setup:

```bash
# Check CUDA_HOME is set
echo $CUDA_HOME

# Verify nvcc is accessible
nvcc --version

# Check CUDA libraries
ls $CUDA_HOME/lib64/libcudart.so*
```

#### Step 4: Install flash-attn

Now you can install flash-attn:

```bash
pip install flash-attn==2.7.3 --no-build-isolation
```

### Complete Installation Script

Here's a complete installation script for DeepSeek-OCR:

```bash
#!/bin/bash

# 1. Create conda environment
conda create -n deepseek-ocr python=3.12.9 -y
conda activate deepseek-ocr

# 2. Set CUDA_HOME (adjust path to your CUDA installation)
export CUDA_HOME=/usr/local/cuda-11.8
export PATH=$CUDA_HOME/bin:$PATH
export LD_LIBRARY_PATH=$CUDA_HOME/lib64:$LD_LIBRARY_PATH

# Optional: Make it permanent for this conda environment
conda env config vars set CUDA_HOME=/usr/local/cuda-11.8

# 3. Verify CUDA setup
echo "CUDA_HOME: $CUDA_HOME"
nvcc --version

# 4. Install PyTorch with CUDA 11.8
pip install torch==2.6.0 torchvision==0.21.0 torchaudio==2.6.0 --index-url https://download.pytorch.org/whl/cu118

# 5. Install vLLM (download the wheel file first)
# Download from: https://github.com/vllm-project/vllm/releases/tag/v0.8.5
pip install vllm-0.8.5+cu118-cp38-abi3-manylinux1_x86_64.whl

# 6. Install requirements
pip install -r requirements.txt

# 7. Install flash-attn
pip install flash-attn==2.7.3 --no-build-isolation

# 8. Verify installation
python -c "import torch; print(f'PyTorch version: {torch.__version__}'); print(f'CUDA available: {torch.cuda.is_available()}'); print(f'CUDA version: {torch.version.cuda}')"
python -c "import flash_attn; print(f'flash-attn version: {flash_attn.__version__}')"
```

### Alternative Solutions

#### Option 1: Use Pre-built flash-attn Wheels

If compilation continues to fail, you can try using pre-built wheels:

```bash
# For CUDA 11.8 and Python 3.12
pip install flash-attn==2.7.3 --no-build-isolation --find-links https://github.com/Dao-AILab/flash-attention/releases
```

#### Option 2: Install CUDA Toolkit via Conda

If you don't have CUDA installed system-wide, you can install it via conda:

```bash
conda activate deepseek-ocr
conda install -c nvidia cuda-toolkit=11.8 -y

# Set CUDA_HOME to conda environment
export CUDA_HOME=$CONDA_PREFIX
conda env config vars set CUDA_HOME=$CONDA_PREFIX

# Reactivate environment
conda deactivate
conda activate deepseek-ocr

# Now install flash-attn
pip install flash-attn==2.7.3 --no-build-isolation
```

#### Option 3: Use Docker (Recommended for Production)

For a consistent environment, consider using Docker:

```dockerfile
FROM nvidia/cuda:11.8.0-devel-ubuntu22.04

# Install Python and dependencies
RUN apt-get update && apt-get install -y \
    python3.12 \
    python3-pip \
    git \
    && rm -rf /var/lib/apt/lists/*

# Set CUDA_HOME
ENV CUDA_HOME=/usr/local/cuda-11.8
ENV PATH=$CUDA_HOME/bin:$PATH
ENV LD_LIBRARY_PATH=$CUDA_HOME/lib64:$LD_LIBRARY_PATH

# Install DeepSeek-OCR
WORKDIR /app
COPY requirements.txt .
RUN pip install torch==2.6.0 torchvision==0.21.0 torchaudio==2.6.0 --index-url https://download.pytorch.org/whl/cu118
RUN pip install -r requirements.txt
RUN pip install flash-attn==2.7.3 --no-build-isolation

# Copy application code
COPY . .

CMD ["/bin/bash"]
```

### Troubleshooting

#### Error: "nvcc not found"
- Install CUDA Toolkit with development tools
- Or use conda: `conda install -c nvidia cuda-toolkit=11.8`

#### Error: "version GLIBCXX_3.4.30 not found"
- Update gcc/g++: `conda install -c conda-forge gcc_linux-64 gxx_linux-64`

#### Error: "ninja: build stopped: subcommand failed"
- Install ninja: `pip install ninja`
- Or use conda: `conda install ninja`

#### Error: Compilation takes too long or runs out of memory
- Limit parallel compilation: `MAX_JOBS=4 pip install flash-attn==2.7.3 --no-build-isolation`

### Verification

After successful installation, verify everything works:

```python
import torch
import flash_attn

print(f"PyTorch version: {torch.__version__}")
print(f"CUDA available: {torch.cuda.is_available()}")
print(f"CUDA version: {torch.version.cuda}")
print(f"flash-attn version: {flash_attn.__version__}")

# Test flash attention
from flash_attn import flash_attn_func
print("flash-attn imported successfully!")
```

### Summary

The key steps to fix Issue #207:
1. **Locate CUDA installation** (usually `/usr/local/cuda-11.8`)
2. **Set CUDA_HOME** environment variable
3. **Verify nvcc is accessible**
4. **Install flash-attn** with `--no-build-isolation` flag

For persistent setup, add CUDA_HOME to your conda environment variables or shell profile.
