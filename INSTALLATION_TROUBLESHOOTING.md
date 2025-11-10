# Installation Troubleshooting Guide for DeepSeek-OCR

## Issue #180: Flash-Attention Installation Hanging (30+ minutes)

### Problem Description
When installing `flash-attn==2.7.3` using `pip install flash-attn==2.7.3 --no-build-isolation`, the build process hangs for over 30 minutes without completing. This occurs because flash-attention needs to be compiled from source, which is:
- **Time-consuming**: Can take 10-60 minutes depending on hardware
- **Resource-intensive**: Requires significant CPU/RAM during compilation
- **CUDA-dependent**: Requires proper CUDA toolkit and compatible GPU drivers

### Root Causes
1. **Compilation from source**: flash-attn 2.7.3 doesn't have pre-built wheels for all configurations
2. **CUDA version mismatch**: Your environment uses CUDA 11.8, but compilation may have issues
3. **Missing build dependencies**: gcc, g++, ninja, or other build tools may be missing or outdated
4. **Insufficient resources**: Limited CPU cores or RAM can cause extremely slow builds

---

## Solutions (Ordered by Recommendation)

### Solution 1: Use Pre-built Wheels (RECOMMENDED - Fastest)

Flash-attention provides pre-built wheels for common configurations. Install directly from their releases:

```bash
# For CUDA 11.8 and Python 3.12
pip install https://github.com/Dao-AILab/flash-attention/releases/download/v2.7.3/flash_attn-2.7.3+cu118torch2.6cxx11abiFALSE-cp312-cp312-linux_x86_64.whl
```

**Available wheel patterns:**
- `flash_attn-2.7.3+cu118torch2.6cxx11abiFALSE-cp312-cp312-linux_x86_64.whl` (Python 3.12, CUDA 11.8, PyTorch 2.6)
- `flash_attn-2.7.3+cu118torch2.6cxx11abiFALSE-cp311-cp311-linux_x86_64.whl` (Python 3.11)
- `flash_attn-2.7.3+cu118torch2.6cxx11abiFALSE-cp310-cp310-linux_x86_64.whl` (Python 3.10)

Check available wheels at: https://github.com/Dao-AILab/flash-attention/releases/tag/v2.7.3

---

### Solution 2: Install Build Dependencies First

If you must build from source, ensure all dependencies are installed:

```bash
# Install build essentials
sudo yum groupinstall "Development Tools" -y  # For Amazon Linux/RHEL
# OR
sudo apt-get install build-essential -y  # For Ubuntu/Debian

# Install ninja build system (speeds up compilation significantly)
pip install ninja packaging wheel

# Verify CUDA is properly installed
nvcc --version

# Now install flash-attn with proper flags
MAX_JOBS=4 pip install flash-attn==2.7.3 --no-build-isolation
```

**Note**: `MAX_JOBS=4` limits parallel compilation jobs to prevent memory exhaustion.

---

### Solution 3: Use Alternative Installation Method

Try installing with different flags:

```bash
# Method A: With build isolation (may work better in some cases)
pip install flash-attn==2.7.3

# Method B: From git with specific commit
pip install git+https://github.com/Dao-AILab/flash-attention.git@v2.7.3

# Method C: Use pip with verbose output to see progress
pip install flash-attn==2.7.3 --no-build-isolation -v
```

---

### Solution 4: Use Compatible Alternative Version

If 2.7.3 continues to fail, try a different version:

```bash
# Try 2.6.3 (more stable, widely tested)
pip install flash-attn==2.6.3 --no-build-isolation

# Or try 2.7.0
pip install flash-attn==2.7.0 --no-build-isolation
```

**Note**: You may need to adjust code if using a different version.

---

### Solution 5: Skip Flash-Attention (Fallback Option)

DeepSeek-OCR can work without flash-attention, though with reduced performance:

1. **Modify the model loading code** to use standard attention:

```python
# In run_dpsk_ocr.py or your inference script
# Change from:
model = AutoModel.from_pretrained(
    model_name, 
    _attn_implementation='flash_attention_2',  # Remove this line
    trust_remote_code=True, 
    use_safetensors=True
)

# To:
model = AutoModel.from_pretrained(
    model_name, 
    _attn_implementation='sdpa',  # Use PyTorch's scaled dot-product attention
    trust_remote_code=True, 
    use_safetensors=True
)
```

2. **Skip flash-attn installation** in requirements

**Trade-offs**:
- ✅ Easier installation
- ✅ No compilation needed
- ❌ Slower inference (20-40% slower)
- ❌ Higher memory usage

---

## Recommended Installation Workflow

### For Most Users (Quick Setup):

```bash
# 1. Create environment
conda create -n deepseek-ocr python=3.12.9 -y
conda activate deepseek-ocr

# 2. Install PyTorch
pip install torch==2.6.0 torchvision==0.21.0 torchaudio==2.6.0 --index-url https://download.pytorch.org/whl/cu118

# 3. Install vLLM (download wheel first)
pip install vllm-0.8.5+cu118-cp38-abi3-manylinux1_x86_64.whl

# 4. Install other requirements
pip install -r requirements.txt

# 5. Install flash-attn from pre-built wheel (RECOMMENDED)
pip install https://github.com/Dao-AILab/flash-attention/releases/download/v2.7.3/flash_attn-2.7.3+cu118torch2.6cxx11abiFALSE-cp312-cp312-linux_x86_64.whl
```

### For Advanced Users (Build from Source):

```bash
# Follow steps 1-4 above, then:

# 5a. Install build dependencies
pip install ninja packaging wheel

# 5b. Build with limited parallelism
MAX_JOBS=4 pip install flash-attn==2.7.3 --no-build-isolation -v
```

---

## Verification

After installation, verify flash-attention works:

```python
import torch
from flash_attn import flash_attn_func

print("Flash-attention installed successfully!")
print(f"Flash-attn version: {torch.ops.flash_attn.__version__ if hasattr(torch.ops, 'flash_attn') else 'N/A'}")
```

---

## Troubleshooting Common Errors

### Error: "CUDA_HOME environment variable is not set"
```bash
export CUDA_HOME=/usr/local/cuda-11.8
export PATH=$CUDA_HOME/bin:$PATH
export LD_LIBRARY_PATH=$CUDA_HOME/lib64:$LD_LIBRARY_PATH
```

### Error: "ninja: build stopped: subcommand failed"
```bash
# Reduce parallel jobs
MAX_JOBS=2 pip install flash-attn==2.7.3 --no-build-isolation
```

### Error: "gcc: error trying to exec 'cc1plus': execvp: No such file or directory"
```bash
# Install g++
sudo yum install gcc-c++ -y  # Amazon Linux/RHEL
# OR
sudo apt-get install g++ -y  # Ubuntu/Debian
```

### Build appears frozen (no output for 10+ minutes)
- **This is normal** for flash-attention compilation
- Use `-v` flag to see detailed progress: `pip install flash-attn==2.7.3 --no-build-isolation -v`
- Be patient: compilation can take 20-60 minutes on slower systems
- Consider using pre-built wheels instead (Solution 1)

---

## Performance Comparison

| Method | Installation Time | Inference Speed | Memory Usage |
|--------|------------------|-----------------|--------------|
| Pre-built wheel | 1-2 minutes | Fast (baseline) | Low |
| Build from source | 20-60 minutes | Fast (baseline) | Low |
| SDPA fallback | 1-2 minutes | Slower (70-80%) | Higher (+20%) |

---

## Additional Resources

- Flash-Attention GitHub: https://github.com/Dao-AILab/flash-attention
- Flash-Attention Releases: https://github.com/Dao-AILab/flash-attention/releases
- DeepSeek-OCR Issues: https://github.com/deepseek-ai/DeepSeek-OCR/issues
- vLLM Documentation: https://docs.vllm.ai/

---

## Quick Reference Commands

```bash
# Check Python version
python --version

# Check CUDA version
nvcc --version
nvidia-smi

# Check installed packages
pip list | grep -E "flash|torch|vllm"

# Uninstall flash-attn if needed
pip uninstall flash-attn -y

# Monitor build progress (in another terminal)
watch -n 1 'ps aux | grep -E "gcc|g\+\+|ninja"'
```

---

## Contact & Support

If issues persist:
1. Check existing issues: https://github.com/deepseek-ai/DeepSeek-OCR/issues
2. Create new issue with:
   - Python version (`python --version`)
   - CUDA version (`nvcc --version`)
   - PyTorch version (`pip show torch`)
   - Full error log
   - System specs (CPU, RAM, GPU)
