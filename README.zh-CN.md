# Hflash (`hflash`)

[English](README.md) | **简体中文** | [日本語](README.ja.md)

> **GPU 批量并行过程控制仿真器、38 族工业机理装置库、跨平台 Web 工作台与 AIOGym-Bench H5 评测工具包。**

`hflash` 为多变量工业过程控制、强化学习（RL）、在线跟师纠偏（DAgger）、在线辨识与预测控制（MPC）研究提供高速、确定、零作弊的统一仿真与评测平台。底层物理步进全程在纯 `torch.no_grad()` 下高速前向推进（零仿真器计算图开销），完全独立运行，不绑定任何模型结构或训练框架。

## 核心特性

- **两层即插即用接口 + 底层函数内核**：单场景标准接口 `hflash.make("QTank-v1")`（默认真实物理工程单位）、GPU 批量高速向量环境 `hflash.make_vec("nodiff_curriculum", num_envs=32, tensors=True)`（支持零拷贝 PyTorch 张量与跨窗口连续续跑 `resume_next_window()`），以及零封装开销的纯函数步进内核 `hflash.reset` / `hflash.observe` / `hflash.step` / `hflash.physics_state`。
- **统一两分法——训练（18 族机理场景 + 9 类生成场景）与评测（20 族机理场景 + 冻结赛道）**：
  - **训练 · 机理场景（18 族）**：真实一阶原理 ODE/DAE 工业装置（`hflash.list_plants(split="train")`，MIT 许可）；
  - **训练 · 生成场景（9 类 + 6 套配比）**：覆盖守恒液位链、硬边界驻停、强非线性与增益反转、大纯滞后与反向响应、跨工况牌号切换、低负荷变滞后、多谐波周期扰动、多发并发故障、纯大幅不可测阶跃负荷冲击（`step_load_shock`）；
  - **评测（20 族未见机理场景 + 冻结综合赛道）**：含 14 族 MIT 许可与 6 族第三方署名机理装置（可用 `include_contrib=False` 仅保留 MIT 许可）以及多规模多变量、漂移、故障、盲控与串级冻结赛道，统一由编译期符号雅可比 + L-稳定 ROS2 隐式求解器驱动。
- **AIOGym-Bench H5 客观冻结基准**：4 档零泄漏工业参照（含纯 `no_grad` RTI-SQP `OracleNMPC`）+ 4 个核心数字 + 1 个防虚高兜底 + 7 项 1 秒级自动防作弊门禁（`hflash.conform()` / `python -m hflash.bench check`）。
- **Hflash Studio 跨平台 Web 工作台（macOS / Windows / Linux）**：零额外 Python 依赖、免安装 Node.js，一条命令启动浏览器交互式控制室（按「训练（机理/生成）· 评测」分类浏览、ISA-101 流程画面与通用拓扑流、耦合矩阵、`PhysicsState` X-Ray 透视、手操阀门与实时故障注入、同工况控制器对比竞技场、7 项门禁实时体检）。

## 快速安装

```bash
# 先按本机 CUDA / MPS / CPU 环境安装 PyTorch，再安装 hflash：
pip install -e ".[test]"
```

## 启动 Hflash Studio（Web 交互界面）

```bash
python -m hflash.studio
# 或安装后直接运行控制台命令（自动打开浏览器，支持 macOS / Windows / Linux）：
hflash-studio --port 7860
# 无桌面 Linux / SSH 服务器模式：
python -m hflash.studio --host 0.0.0.0 --port 7860 --no-browser
```

## 10 行上手

```python
import numpy as np
import torch
import hflash

# 1. 单装置交互（默认真实物理工程单位）
env = hflash.make("FCCU-v1", units="physical", seed=0)
obs, info = env.reset()
obs, reward, terminated, truncated, info = env.step(np.zeros(env.nmv, dtype=np.float32))

# 2. GPU 批量高速前向采样（纯 torch.no_grad()，零拷贝张量 + 特权状态快照）
venv = hflash.make_vec("nodiff_curriculum", num_envs=32, seed=0, tensors=True)
obs_b, _ = venv.reset()
obs_b, rew_b, term_b, trunc_b, info_b = venv.step(torch.zeros(32, venv.nmv))
priv = venv.physics_state()  # 仅限训练期非对称价值网络使用

# 3. 7 项防作弊自检（< 1 秒）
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

- **完整使用手册与 38 族装置清单**：[English](docs/hflash.md) | [简体中文](docs/hflash.zh-CN.md) | [日本語](docs/hflash.ja.md)
- **AIOGym-Bench H5 评测标准说明**：[English](docs/aiogym-bench.md) | [简体中文](docs/aiogym-bench.zh-CN.md) | [日本語](docs/aiogym-bench.ja.md)
- 可运行示例脚本：`examples/hflash/`（01 单装置、02 黑盒 RL 采样与非对称 Critic、03 多场景课程向量环境、04 基准评测）
- 文献引用与第三方许可说明：[CITATIONS.bib](CITATIONS.bib)、[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

## 许可证

核心代码、Studio 前端以及 32 族 MIT 机理场景（训练 18 族 + 评测 14 族）均采用 [MIT 许可证](LICENSE)。其余 6 族第三方署名评测场景物理隔离在 `hflash/plants/contrib_suite/`，具体署名见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

## 上游同步说明

本仓库（`M3rcyzzz/Hflash`）为 [M3rcyzzz/AIOGym2](https://github.com/M3rcyzzz/AIOGym2) 中 `hflash` 独立仿真与评测包的自动镜像发行仓：每次 `AIOGym2` 主线更新 `hflash` 相关代码后，通过 GitHub Actions 自动校验并同步推送至本仓库 `main` 分支（每次提交信息附带 `Synced-From` 上游提交号）。
