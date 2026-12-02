# Hflash (`hflash`)

[English](README.md) | [简体中文](README.zh-CN.md) | **日本語**

> **GPU バッチ並列プロセス制御シミュレータ、38 族の第一原理プラント群、クロスプラットフォーム Web Studio、および AIOGym-Bench H5 評価ツールキット。**

`hflash` は多変数産業プロセス制御、強化学習（RL）、オンライン DAgger、システム同定、モデル予測制御（MPC）研究のための高速・決定論的・ゼロリークな統合シミュレーション＆評価基盤です。すべての物理ステップは純粋な `torch.no_grad()`（計算グラフ構築ゼロ）で高速実行され、特定のモデル構造や学習フレームワークから完全に独立しています。

## 主な特徴

- **2 階層 Gym API ＋ 純関数カーネル**：単一シナリオ `hflash.make("QTank-v1")`（既定で物理工学単位）、GPU バッチ並列 `hflash.make_vec("nodiff_curriculum", num_envs=32, tensors=True)`（ゼロコピー PyTorch テンソル＋ウィンドウ間連続引き継ぎ `resume_next_window()`）、ゼロオーバーヘッド関数カーネル `hflash.reset` / `observe` / `step` / `physics_state`。
- **統一 2 区分——学習（メカニスティック 18 族＋生成 9 種）と評価（メカニスティック 20 族＋凍結トラック）**：
  - **学習 · メカニスティック（18 族）**：第一原理 ODE/DAE プラント（`hflash.list_plants(split="train")`、MIT）；
  - **学習 · 生成シナリオ（9 種＋6 配合）**：質量保存タンク連鎖（`STOCK`）、0%/100% バルブ境界パーキング、強非線形＆ゲイン反転、28–64 ステップ長大無駄時間＆逆応答、3–5 倍ドリフト付き銘柄切替、低負荷スティクション、多高調波周期外乱、3 スロット同時 `FaultSpec` 故障、大型不可測ステップ負荷外乱（`step_load_shock`）；
  - **評価（未見メカニスティック 20 族＋凍結トラック）**：MIT 14 族＋物理分離された帰属明記 6 族（`include_contrib=False` で MIT のみに限定可能）および多規模 MIMO・ドリフト・故障・無ペア・カスケード凍結トラック。解析ヤコビアン＋L-安定 ROS2 陰解法ソルバで統一駆動。
- **AIOGym-Bench H5 客観・凍結ベンチマーク**：4 段階ゼロリーク参照（純 `no_grad` RTI-SQP `OracleNMPC` を含む）、4 つの主要指標＋1 つの生損失アンカー、1 秒未満で完了する 7 項目自動不正防止関門（`hflash.conform()` / `python -m hflash.bench check`）。
- **Hflash Studio（macOS / Windows / Linux 対応 Web UI）**：Tier0 Design System と ISA-101 HMI 準拠。Python 標準ライブラリで配信されるため Node.js・追加依存ゼロで起動でき、学習／評価の統一ナビゲーション、動的 P&ID＆汎用信号フロー図、結合行列 `K`、特権 `PhysicsState` X-Ray、手動スライダ、リアルタイム故障注入、同条件比較アリーナ、ワンクリック 7 関門監査を完備。

## インストール

```bash
# お使いの CUDA / MPS / CPU 環境に合わせて PyTorch を先に導入したうえで実行：
pip install -e ".[test]"
```

## Hflash Studio（Web UI）の起動

```bash
python -m hflash.studio
# またはインストール後のコマンド（macOS / Windows / Linux でブラウザを自動起動）：
hflash-studio --port 7860
# ヘッドレス Linux / SSH サーバ向け：
python -m hflash.studio --host 0.0.0.0 --port 7860 --no-browser
```

## 10 行クイックスタート

```python
import numpy as np
import torch
import hflash

# 1. 単一プラント（既定で物理工学単位）
env = hflash.make("FCCU-v1", units="physical", seed=0)
obs, info = env.reset()
obs, reward, terminated, truncated, info = env.step(np.zeros(env.nmv, dtype=np.float32))

# 2. GPU バッチ高速ロールアウト（純 torch.no_grad()・ゼロコピー・特権真値取得）
venv = hflash.make_vec("nodiff_curriculum", num_envs=32, seed=0, tensors=True)
obs_b, _ = venv.reset()
obs_b, rew_b, term_b, trunc_b, info_b = venv.step(torch.zeros(32, venv.nmv))
priv = venv.physics_state()  # 学習時非対称クリティック専用

# 3. 7 項目ゼロリーク自動監査（< 1 秒）
gates = hflash.conform()
assert all(g.passed for g in gates)
```

## CLI ベンチマーク評価

```bash
python -m hflash.bench list
python -m hflash.bench check
python -m hflash.bench eval --suite synth-12x5 --ctl static_mpc --n 8 --windows 1 --steps 120
```

## 公式ドキュメント・サンプル

- **公式ガイド＆38 プラント一覧**：[English](docs/hflash.md) | [简体中文](docs/hflash.zh-CN.md) | [日本語](docs/hflash.ja.md)
- **AIOGym-Bench H5 評価仕様**：[English](docs/aiogym-bench.md) | [简体中文](docs/aiogym-bench.zh-CN.md) | [日本語](docs/aiogym-bench.ja.md)
- 実行可能サンプル：`examples/hflash/`（`01_single_plant.py`、`02_blackbox_rl_rollout.py`、`03_vec_env_curriculum.py`、`04_aiogym_bench_eval.py`）
- 参考文献・第三方ライセンス：[CITATIONS.bib](CITATIONS.bib)、[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

## ライセンス

コア実装、Studio UI および MIT メカニスティック 32 族（学習 18 族＋評価 14 族）は [MIT ライセンス](LICENSE) で公開されています。帰属明記の評価シナリオ 6 族は `hflash/plants/contrib_suite/` に物理分離されており、詳細は [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) を参照してください。

## 上流自動同期について

本リポジトリ（`M3rcyzzz/Hflash`）は [M3rcyzzz/AIOGym2](https://github.com/M3rcyzzz/AIOGym2) における `hflash` パッケージの自動同期公開ミラーです。`AIOGym2` `main` への変更は GitHub Actions で監査されたのち、`Synced-From` コミット情報付きで本リポジトリへ自動反映されます。
