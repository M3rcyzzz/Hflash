# Hflash

**English** | [简体中文](README.zh-CN.md) | [日本語](README.ja.md)

Hflash is a batched industrial process simulator and evaluation suite for multivariable control.

It compiles mechanistic differential-algebraic plants alongside procedural multivariable dynamics into a vectorized PyTorch runtime, paired with `AIOGym Bench` and a local studio.

## Install

```bash
python -m pip install torch
python -m pip install -e ".[test]"
```

## Usage

```python
import numpy as np
import hflash

env = hflash.make("FCCU-v1", units="physical", seed=42)
obs, info = env.reset()
obs, reward, terminated, truncated, info = env.step(np.zeros(env.nmv, dtype=np.float32))
```

```bash
python -m hflash.studio
python -m hflash.bench check
```

## Documentation

- [Guide & Plant Registry](docs/hflash.md) ([中文](docs/hflash.zh-CN.md) · [日本語](docs/hflash.ja.md))
- [AIOGym Bench](docs/aiogym-bench.md) ([中文](docs/aiogym-bench.zh-CN.md) · [日本語](docs/aiogym-bench.ja.md))
- [Third-Party Notices](THIRD_PARTY_NOTICES.md) · [Citations](CITATIONS.bib)

Mirrored from [M3rcyzzz/AIOGym2](https://github.com/M3rcyzzz/AIOGym2). [MIT License](LICENSE).
