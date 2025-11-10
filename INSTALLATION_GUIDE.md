# DeepSeek-OCR Installation Guide

## Common Installation Issues and Solutions

### Issue #187: Installation Stuck at "Building wheel for flash-attn"

**Problem:** The installation hangs at `Building wheel for flash-attn (setup.py) ...`

**Root Cause:** Building flash-attn from source is extremely time-consuming (10-60+ minutes) and resource-intensive. It requires:
- CUDA toolkit and compatible GPU drivers
- Significant compilation time
- High memory usage during build

**Solutions:**

#### Solution 1: Use Pre-built Wheels (Recommended)

Instead of building from source, use pre-built wheels from the official flash-attn repository:

```bash
# For CUDA 11.8 and Python 3.12
pip install https://github.com/Dao-AILab/flash-attention/releases/download/v2.7.3/flash_attn-2.7.3+cu118torch2.6cxx11abiFALSE-cp312-cp312-linux_x86_64.whl
```

**Available pre-built wheels for flash-attn 2.7.3:**

| Python Version | CUDA Version | Wheel URL |
|----------------|--------------|-----------|
| 3.12 | 11.8 | https://github.com/Dao-AILab/flash-attention/releases/download/v2.7.3/flash_attn-2.7.3+cu118torch2.6cxx11abiFALSE-cp312-cp312-linux_x86_64.whl |
| 3.11 | 11.8 | https://github.com/Dao-AILab/flash-attention/releases/download/v2.7.3/flash_attn-2.7.3+cu118torch2.6cxx11abiFALSE-cp311-cp311-linux_x86_64.whl |
| 3.10 | 11.8 | https://github.com/Dao-AILab/flash-attention/releases/download/v2.7.3/flash_attn-2.7.3+cu118torch2.6cxx11abiFALSE-cp310-cp310-linux_x86_64.whl |
| 3.9 | 11.8 | https://github.com/Dao-AILab/flash-attention/releases/download/v2.7.3/flash_attn-2.7.3+cu118torch2.6cxx11abiFALSE-cp39-cp39-linux_x86_64.whl |
| 3.8 | 11.8 | https://github.com/Dao-AILab/flash-attention/releases/download/v2.7.3/flash_attn-2.7.3+cu118torch2.6cxx11abiFALSE-cp38-cp38-linux_x86_64.whl |

For other CUDA versions (12.1, 12.4, 12.6), check the [flash-attention releases page](https://github.com/Dao-AILab/flash-attention/releases/tag/v2.7.3).

#### Solution 2: Wait for Build to Complete

If you must build from source, **be patient**. The build process can take:
- **10-30 minutes** on high-end systems (RTX 4090, A100)
- **30-60+ minutes** on mid-range systems (RTX 3080, V100)
- **1-2+ hours** on older systems

**Monitor the build progress:**
```bash
# In another terminal, monitor GPU usage
watch -n 1 nvidia-smi

# Monitor CPU and memory
htop
```

The build is working if you see:
- High CPU usage (compilation)
- GPU memory allocated (CUDA compilation)
- Python process consuming resources

#### Solution 3: Use Alternative Installation Method

If pre-built wheels are not available for your configuration:

```bash
# Install build dependencies first
pip install ninja packaging wheel

# Set environment variables to speed up compilation
export MAX_JOBS=4  # Adjust based on your CPU cores
export FLASH_ATTENTION_FORCE_BUILD=TRUE

# Install with verbose output to see progress
pip install flash-attn==2.7.3 --no-build-isolation -v
```

#### Solution 4: Skip flash-attn (Not Recommended)

If you cannot install flash-attn, you can use the model without it, but **performance will be significantly degraded**:

```python
# In your code, use standard attention instead
model = AutoModel.from_pretrained(
    model_name,
    _attn_implementation='sdpa',  # Use PyTorch SDPA instead of flash_attention_2
    trust_remote_code=True,
    use_safetensors=True
)
```

## Complete Installation Steps (Recommended)

### Step 1: Create Conda Environment
```bash
conda create -n deepseek-ocr python=3.12.9 -y
conda activate deepseek-ocr
```

### Step 2: Install PyTorch
```bash
pip install torch==2.6.0 torchvision==0.21.0 torchaudio==2.6.0 --index-url https://download.pytorch.org/whl/cu118
```

### Step 3: Install vLLM
```bash
# Download vLLM wheel from https://github.com/vllm-project/vllm/releases/tag/v0.8.5
pip install vllm-0.8.5+cu118-cp38-abi3-manylinux1_x86_64.whl
```

### Step 4: Install Requirements
```bash
pip install -r requirements.txt
```

### Step 5: Install flash-attn (Use Pre-built Wheel)
```bash
# For Python 3.12 + CUDA 11.8
pip install https://github.com/Dao-AILab/flash-attention/releases/download/v2.7.3/flash_attn-2.7.3+cu118torch2.6cxx11abiFALSE-cp312-cp312-linux_x86_64.whl
```

### Step 6: Verify Installation
```bash
python -c "import flash_attn; print(flash_attn.__version__)"
python -c "import torch; print(f'PyTorch: {torch.__version__}'); print(f'CUDA available: {torch.cuda.is_available()}')"
```

## Troubleshooting

### Check Your Python Version
```bash
python --version
```

### Check Your CUDA Version
```bash
nvcc --version
nvidia-smi
```

### Check Installed Packages
```bash
pip list | grep -E "torch|flash|vllm"
```

### Common Error Messages

#### "CUDA_HOME environment variable is not set"
```bash
export CUDA_HOME=/usr/local/cuda
export PATH=$CUDA_HOME/bin:$PATH
export LD_LIBRARY_PATH=$CUDA_HOME/lib64:$LD_LIBRARY_PATH
```

#### "ninja: build stopped: subcommand failed"
```bash
pip install ninja
```

#### "ImportError: cannot import name 'flash_attn_cuda'"
This means flash-attn was not properly compiled. Reinstall using pre-built wheels.

## System Requirements

- **OS:** Linux (Ubuntu 20.04+, CentOS 7+)
- **GPU:** NVIDIA GPU with CUDA Compute Capability 7.5+ (RTX 2000 series or newer, V100, A100)
- **CUDA:** 11.8 or 12.x
- **RAM:** 16GB+ recommended
- **Disk Space:** 10GB+ free space

## Additional Resources

- [flash-attn GitHub](https://github.com/Dao-AILab/flash-attention)
- [flash-attn Installation Guide](https://github.com/Dao-AILab/flash-attention#installation-and-features)
- [vLLM Documentation](https://docs.vllm.ai/)
- [DeepSeek-OCR Paper](https://arxiv.org/abs/2510.18234)

## Getting Help

If you continue to experience issues:

1. Check the [GitHub Issues](https://github.com/deepseek-ai/DeepSeek-OCR/issues)
2. Join the [Discord Community](https://discord.gg/Tc7c45Zzu5)
3. Provide the following information when reporting issues:
   - Python version (`python --version`)
   - CUDA version (`nvcc --version`)
   - GPU model (`nvidia-smi`)
   - Full error message
   - Installation command used
