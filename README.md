# Hflash (`hflash`)

**English** | [简体中文](README.zh-CN.md) | [日本語](README.ja.md)

> **GPU-batched process control simulator, 38-plant mechanistic suite, cross-platform Web Studio, and AIOGym-Bench H5 evaluation toolkit.**

`hflash` provides a fast, deterministic, zero-leakage simulation and evaluation platform for multivariable process control, reinforcement learning (RL), online DAgger, system identification, and model predictive control (MPC). All physics stepping runs strictly under pure `torch.no_grad()` (zero autograd graph overhead) with zero coupling to any model architecture or training framework.

## Key Features

- **Two-Layer Gym API + Pure Functional Kernel**: Single-scene `hflash.make("QTank-v1")` (defaults to true physical engineering units), GPU-batched `hflash.make_vec("nodiff_curriculum", num_envs=32, tensors=True)` (zero-copy PyTorch tensors + multi-window `resume_next_window()`), and zero-overhead functional kernel `hflash.reset` / `observe` / `step` / `physics_state`.
- **Unified Two-Way Taxonomy — Training (18 Mechanistic + 9 Generated Scenes) & Evaluation (20 Mechanistic Scenes + Frozen Tracks)**:
  - **Training · Mechanistic scenes (18)**: First-principles ODE/DAE industrial units (`hflash.list_plants(split="train")`, MIT).
  - **Training · Generated scenes (9 + 6 mixtures)**: Conserving vessel chains (`STOCK`), hard 0%/100% boundary parking, strong nonlinearity & gain reversal, stratified 28–64 step dead times & RHP inverse response, reachable grade transitions with 3–5× drift, low-load turndown stiction, multi-harmonic periodic loads, concurrent 3-slot `FaultSpec`, and pure unmeasured `step_load_shock`.
  - **Evaluation (20 unseen mechanistic scenes + frozen tracks)**: 14 MIT-licensed + 6 isolated attributed mechanistic benchmarks (opt out via `include_contrib=False`) plus frozen MIMO, drift, fault, blind-pairing, and cascade tracks (`AIOGym-Bench H5`), all compiled with analytical symbolic Jacobians and L-stable ROS2 implicit solvers.
- **AIOGym-Bench H5**: 4 zero-leakage reference tiers (including pure `no_grad` RTI-SQP `OracleNMPC`), 4 core metrics + 1 raw-loss anchor, and 7 sub-second anti-cheat conformance gates (`hflash.conform()` / `python -m hflash.bench check`).
- **Hflash Studio (macOS / Windows / Linux Web UI)**: Built on the Tier0 Design System & ISA-101 HMI standards; served by Python's stdlib with zero Node.js runtime or extra Python deps—featuring unified Training / Evaluation browsing, live P&IDs & universal signal-flow topology, Coupling Matrix `K`, privileged `PhysicsState` X-Ray, manual valve sliders, live fault injection, paired multi-controller Arena, and 1-click 7-gate audit.

## Quick Install

```bash
# Install PyTorch first for your CUDA / MPS / CPU environment, then:
pip install -e ".[test]"
```

## Launch Hflash Studio (Web UI)

```bash
python -m hflash.studio
# Or via the installed console entrypoint (auto-opens browser on macOS / Windows / Linux):
hflash-studio --port 7860
# Headless Linux / SSH server mode:
python -m hflash.studio --host 0.0.0.0 --port 7860 --no-browser
```

## 10-Line Quickstart

```python
import numpy as np
import torch
import hflash

# 1. Single plant (true physical engineering units by default)
env = hflash.make("FCCU-v1", units="physical", seed=0)
obs, info = env.reset()
obs, reward, terminated, truncated, info = env.step(np.zeros(env.nmv, dtype=np.float32))

# 2. GPU-batched black-box rollouts (pure torch.no_grad(), zero-copy tensors + privileged state)
venv = hflash.make_vec("nodiff_curriculum", num_envs=32, seed=0, tensors=True)
obs_b, _ = venv.reset()
obs_b, rew_b, term_b, trunc_b, info_b = venv.step(torch.zeros(32, venv.nmv))
priv = venv.physics_state()  # Training-time asymmetric critics only

# 3. 7-gate zero-leakage conformance audit (< 1 s)
gates = hflash.conform()
assert all(g.passed for g in gates)
```

## CLI Benchmark Evaluation

```bash
python -m hflash.bench list
python -m hflash.bench check
python -m hflash.bench eval --suite synth-12x5 --ctl static_mpc --n 8 --windows 1 --steps 120
```

## Documentation & Examples

- **Official Guide & 38-Plant Registry**: [English](docs/hflash.md) | [简体中文](docs/hflash.zh-CN.md) | [日本語](docs/hflash.ja.md)
- **AIOGym-Bench H5 Specification**: [English](docs/aiogym-bench.md) | [简体中文](docs/aiogym-bench.zh-CN.md) | [日本語](docs/aiogym-bench.ja.md)
- Runnable examples: `examples/hflash/` (`01_single_plant.py`, `02_blackbox_rl_rollout.py`, `03_vec_env_curriculum.py`, `04_aiogym_bench_eval.py`)
- Citations & third-party notices: [CITATIONS.bib](CITATIONS.bib), [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

## License

Core engine, Studio UI, and all 32 MIT mechanistic scenes (18 training + 14 evaluation) are released under the [MIT License](LICENSE). The remaining 6 attributed evaluation mechanistic scenes are physically isolated in `hflash/plants/contrib_suite/` with full attribution in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Upstream Sync

This repository (`M3rcyzzz/Hflash`) is the automated standalone public mirror of `hflash` from [M3rcyzzz/AIOGym2](https://github.com/M3rcyzzz/AIOGym2). Every update to `hflash` on `AIOGym2` `main` is verified in GitHub Actions and mirrored here with `Synced-From` provenance in the commit message.
