# SonarSplat training on Google Colab

This setup installs the dependencies for the `infra_360_1` novel-view synthesis
training script in an isolated Python 3.10 environment. The setup uses PyTorch
2.6 and CUDA 12.6, following the versions in the repository's Dockerfile.

## Install

Select an NVIDIA GPU in **Runtime → Change runtime type** before running this
cell. The dependency setup has been used on Colab T4 and L4. Building the CUDA
extensions may take several minutes.

```bash
%%bash
set -euo pipefail

nvidia-smi
git clone --recurse-submodules https://github.com/umfieldrobotics/sonar_splat.git /content/sonar_splat
cd /content/sonar_splat

env_dir=/content/sonarsplat-py310
mamba_dir=/content/sonarsplat-mamba
mkdir -p "$mamba_dir"
archive=$(mktemp)
curl -fL --retry 3 https://micro.mamba.pm/api/micromamba/linux-64/latest -o "$archive"
tar -xjf "$archive" -C "$mamba_dir" bin/micromamba
rm "$archive"
micromamba="$mamba_dir/bin/micromamba"
export MAMBA_ROOT_PREFIX="$mamba_dir/root"

"$micromamba" create -y -p "$env_dir" -c conda-forge python=3.10 pip
"$micromamba" install -y -p "$env_dir" -c nvidia/label/cuda-12.6.3 -c conda-forge \
  cuda-version=12.6 'cuda-nvcc=12.6.*' 'cuda-libraries-dev=12.6.*'

export CUDA_HOME="$env_dir"
export PATH="$env_dir/bin:$PATH"
export CPATH="$CUDA_HOME/targets/x86_64-linux/include:$CUDA_HOME/include${CPATH:+:$CPATH}"
export LIBRARY_PATH="$CUDA_HOME/targets/x86_64-linux/lib:$CUDA_HOME/lib${LIBRARY_PATH:+:$LIBRARY_PATH}"
export MAX_JOBS=2

python -m pip install torch==2.6.0 torchvision==0.21.0 --index-url https://download.pytorch.org/whl/cu126
TORCH_CUDA_ARCH_LIST=$(python -c 'import torch; major, minor = torch.cuda.get_device_capability(); print(f"{major}.{minor}")')
export TORCH_CUDA_ARCH_LIST

python -m pip install -r requirements-training.txt
python -m pip install --no-build-isolation \
  'git+https://github.com/rmbrualla/pycolmap@cc7ea4b7301720ac29287dbe450952511b32125e' \
  'git+https://github.com/nerfstudio-project/nerfacc.git@57ccfa14feb94975836ea6913149a86737220f2b' \
  'git+https://github.com/rahul-goel/fused-ssim@1272e21a282342e89537159e4bad508b19b34157'
python -m pip install --no-build-isolation --no-deps -e .
python -m pip check
python -c 'import torch; from gsplat import csrc; assert torch.cuda.is_available(); assert hasattr(csrc, "rasterize_to_indices_in_range_sonargs")'
```

## Train on the official data

Download `infra_360_1` from the [released dataset](https://deepblue.lib.umich.edu/data/concern/data_sets/2b88qd33b).
The scene directory should contain `Config.json` and `Data/*.pkl`. Copy the
scene to the runtime's local disk. If the files are in Google Drive, mount
Drive in a Python cell before copying them.

```python
from google.colab import drive
drive.mount("/content/drive")
```

The training script accepts the scene and output directories as positional
arguments. Change the paths below to match your setup. This script runs
40,000 steps and writes checkpoints, Gaussian PLY files, and evaluation
statistics to the output directory.

```bash
%%bash
set -euo pipefail
cd /content/sonar_splat
export PATH="/content/sonarsplat-py310/bin:$PATH"
export PYTHONPATH="$PWD${PYTHONPATH:+:$PYTHONPATH}"
export MPLBACKEND=Agg

bash scripts/run_nvs_infra_360_1.sh \
  /content/infra_360_1 \
  /content/drive/MyDrive/sonarsplat_infra_360_1
```
