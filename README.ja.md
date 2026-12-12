# Hflash

[English](README.md) | [简体中文](README.zh-CN.md) | **日本語**

Hflash は、多変数産業プロセス制御向けのバッチ並列シミュレータおよび評価スイートです。

第一原理に基づく微分代数プラント群と手続き型の多変数ダイナミクスを PyTorch ランタイムとして統合し、`AIOGym Bench` とローカルスタジオを備えています。

## インストール

```bash
python -m pip install torch
python -m pip install -e ".[test]"
```

## 使用例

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

## ドキュメント

- [ガイド・プラント一覧](docs/hflash.ja.md) ([English](docs/hflash.md) · [中文](docs/hflash.zh-CN.md))
- [AIOGym Bench](docs/aiogym-bench.ja.md) ([English](docs/aiogym-bench.md) · [中文](docs/aiogym-bench.zh-CN.md))
- [サードパーティ表記](THIRD_PARTY_NOTICES.md) · [参考文献](CITATIONS.bib)

[M3rcyzzz/AIOGym2](https://github.com/M3rcyzzz/AIOGym2) より自動同期。[MIT License](LICENSE)。
