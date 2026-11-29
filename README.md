# Hflash (`hflash`)

> **GPU-batched, end-to-end differentiable process control simulator, 38-plant mechanistic suite, and AIOGym-Bench H5 evaluation toolkit.**

`hflash` 为过程控制算法、强化学习、在线辨识与基于梯度的端到端控制研究提供高速、可微、零作弊的统一仿真与评测平台，完全独立运行，不绑定任何模型结构或训练框架。

## 核心特性

- **三层即插即用接口**：单装置标准接口 `hflash.make("FCCU-v1")`（物理工程单位）、GPU 批量可微向量环境 `hflash.make_vec("full_curriculum", num_envs=32, grad=True)`（支持截断反向传播 `detach_graph`）、零开销纯函数可微环境 `hflash.DiffEnv`。
- **9 大反温室随机训练场景 + 5 套课程配比**：覆盖守恒液位链、硬边界驻停、强非线性与增益反转、大纯滞后与反向响应、跨工况牌号切换、低负荷变滞后、多谐波周期扰动、多发并发故障、纯大幅不可测阶跃负荷冲击（`step_load_shock`）。
- **38 族工业机理装置**：24 族 MIT 洁净经典装置（`core_suite`）+ 8 族 MIT 洁净现代工业装置（`modern_suite`）+ 6 族第三方署名工业基准（`contrib_suite`，可用 `include_contrib=False` 一键剔除）。
- **AIOGym-Bench H5 客观冻结基准**：4 档零泄漏工业参照 + 4 个核心数字 + 1 个防虚高兜底 + 7 项 10 秒自动防作弊门禁（`hflash.conform()` / `python -m hflash.bench check`）。

## 快速安装

```bash
# 先按本机 CUDA / MPS / CPU 环境安装 PyTorch，再安装 hflash：
pip install -e ".[test]"
```

## 10 行上手

```python
import numpy as np
import hflash

# 1. 单装置交互（默认物理工程单位）
env = hflash.make("FCCU-v1", units="physical", seed=0)
obs, info = env.reset()
obs, reward, terminated, truncated, info = env.step(np.zeros(env.nmv, dtype=np.float32))

# 2. 端到端可微训练（直接穿过物理方程反向传播）
denv = hflash.DiffEnv.from_prior(16, seed=0, dims="12x5", mixture="full_curriculum")
res = denv.rollout_window(lambda o: o["cv_value"][:, :denv.nmv] * 0.0, window=16)

# 3. 7 项防作弊自检（< 10 秒）
gates = hflash.conform()
assert all(g.passed for g in gates)
```

## 命令行基准评测

```bash
python -m hflash.bench list
python -m hflash.bench check
python -m hflash.bench eval --suite synth-12x5 --ctl static_mpc --n 8 --windows 1 --steps 120
```

## 文档与示例

- 完整使用手册与 38 族装置清单：[docs/hflash.md](docs/hflash.md)
- AIOGym-Bench H5 评测标准说明：[docs/aiogym-bench.md](docs/aiogym-bench.md)
- 可运行示例脚本：`examples/hflash/`（01 单装置、02 PyTorch 可微训练、03 多场景课程向量环境、04 基准评测）
- 文献引用与第三方许可说明：[CITATIONS.bib](CITATIONS.bib)、[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

## 许可证

核心代码、24 族 `core_suite` 与 8 族 `modern_suite` 均采用 [MIT 许可证](LICENSE)。6 族第三方工业基准物理隔离在 `hflash/plants/contrib_suite/`，具体署名见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

## 上游同步说明

本仓库（`M3rcyzzz/Hflash`）为 [M3rcyzzz/AIOGym2](https://github.com/M3rcyzzz/AIOGym2) 中 `hflash` 独立仿真与评测包的自动镜像发行仓：每次 `AIOGym2` 主线更新 `hflash` 相关代码后，通过 GitHub Actions 自动校验并同步推送至本仓库 `main` 分支（每次提交信息附带 `Synced-From` 上游提交号）。
