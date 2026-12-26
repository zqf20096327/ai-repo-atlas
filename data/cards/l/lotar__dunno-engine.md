# lotar/dunno-engine

⭐ 95 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/lotar/dunno-engine) · 个人维护

**在单卡 Blackwell 与 Apple Silicon 上本地推理 LLM 的引擎**

开源推理引擎与部署栈，基于 TensorFold 分支构建，面向单张 RTX 5090/RTX PRO 6000、Colab G4 或 Apple Silicon Mac（Metal 4），在 262K 上下文下运行本地编码模型。核心机制包括 DFlash2 混合投机解码、KV 压缩的长上下文代理（dunno_proxy.py）、按硬件区分的引擎补丁与配置预设，模型权重单独下载不捆绑。README 大量给出 SWE-bench Pro、pi20-bench 等基准的复现命令与遥测数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 CUDA SM120（RTX 5090/RTX PRO 6000）与 Apple Silicon Metal 4 两类硬件路径
- DFlash2 + Suffix-Lookup 混合投机解码与 KV 压缩代理
- 默认 0 B 推理 SSD 写入与 262,144-token 上下文
- README 附带基准复现脚本（swebench/verify_regrade.py 等）

## 适用场景

- 在本地 GPU 或 Mac 上运行 17B 级编码模型做代码任务
- 复现 SWE-bench Pro V2 HARD-51 等基准结果
- 在 Apple Silicon 上以 Metal 4 运行多款 NVFP4 量化模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Deep Unified Neural Network Optimizer — turn a single NVIDIA RTX 5090 (32 GB), RTX PRO 6000 Blackwell (96 GB), Goo
> L5: > **Core Thesis — Intelligence Through Inference:** DUNNO Engine unlocks higher real-world intelligence strictly thr
> L7: **DUNNO Engine** (**Release `1.0.2`** — see `VERSIONING.md`) is an open-source inference engine and deployment stack

## 星数曲线

```mermaid
xychart-beta
    title "lotar/dunno-engine 星数(近 7 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 76 --> 96
    line [77, 89, 91, 93, 94, 95, 95]
```

2026-12-13 77 → 2026-12-26 95（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c392c142ddf1` · [字段定义](../../DATASET.md)*
