# Hflash

[English](README.md) | **简体中文** | [日本語](README.ja.md)

Hflash 是面向多变量工业过程控制的批量仿真与评测套件。

它将机理微分代数装置与程序化多变量过程统一编译为向量化 PyTorch 运行时，内置 `AIOGym Bench` 与本地工作台。

## 安装

```bash
python -m pip install torch
python -m pip install -e ".[test]"
```

## 使用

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

## 文档

- [指南与装置目录](docs/hflash.zh-CN.md) ([English](docs/hflash.md) · [日本語](docs/hflash.ja.md))
- [AIOGym Bench](docs/aiogym-bench.zh-CN.md) ([English](docs/aiogym-bench.md) · [日本語](docs/aiogym-bench.ja.md))
- [第三方声明](THIRD_PARTY_NOTICES.md) · [引用](CITATIONS.bib)

同步自 [M3rcyzzz/AIOGym2](https://github.com/M3rcyzzz/AIOGym2)。[MIT License](LICENSE)。
