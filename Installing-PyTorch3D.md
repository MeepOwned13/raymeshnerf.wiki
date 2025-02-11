[Official instructions](https://github.com/facebookresearch/pytorch3d/blob/main/INSTALL.md)

This page presents the anecdotal install experience I had on Windows in a `venv` environment

## Requirements

0. Configure CUDA
1. Install torch first according to [pytorch.org](https://pytorch.org/)
2. `pip install iopath`
3. `pip install cub`
4. Install [Microsoft C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/)

# Pytorch3D

Clone the official repository
`git clone https://github.com/facebookresearch/pytorch3d.git`

Add torch to build dependencies by adding a `pyproject.toml` file to the repo with the following contents (according to [Missing PEP517 metadata](https://github.com/facebookresearch/pytorch3d/issues/1419))

```
[build-system]
requires = ["setuptools", "wheel", "torch"]
build-backend = "setuptools.build_meta:__legacy__"
```

Finally, install PyTorch3D to your environment
`cd pytorch3d && pip install -e .`