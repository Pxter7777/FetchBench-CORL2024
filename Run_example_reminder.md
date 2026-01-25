# Run_example_reminder
```bash
export CUDA_HOME=/usr/local/cuda-11.7/
export ASSET_PATH=/home/j300/FetchBench-CORL2024-uv/assets/
export VK_ICD_FILENAMES=/usr/share/vulkan/icd.d/nvidia_icd.json
```
## Small FetchMeshCuroboPtdCGNBeta test
```bash
python isaacgymenvs/eval.py task=FetchMeshCuroboPtdCGNBeta scene=benchmark_eval/RigidObjDesk_0
```