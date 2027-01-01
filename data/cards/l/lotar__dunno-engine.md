# lotar/dunno-engine

⭐ 96 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/lotar/dunno-engine) · 个人维护

**单卡/Apple Silicon 本地 LLM 推理引擎与部署栈**

DUNNO Engine 是构建于 TensorFold 之上的混合许可推理引擎与部署栈，面向单卡 CUDA（RTX 5090 SM120、RTX PRO 6000）、Google Colab G4 与 Apple Silicon Metal 4 平台，提供高上下文（262K）本地推理。核心机制为推理时优化：DFlash2 混合推测解码、KV 压缩与代理端上下文压实，默认不写 SSD、不微调权重。附带 SWE-bench Pro V2 评测流水线与 benchmark 文档，模型权重需单独下载、不捆绑分发。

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

- 基于 TensorFold 的 CUDA SM120 与 Apple Silicon Metal 4 引擎补丁
- DFlash2 + Suffix-Lookup 混合推测解码与 proxy 上下文压实
- 262K 上下文、默认 0 字节推理 SSD 写入
- 附带 SWE-bench Pro V2 评测脚本与复现文档

## 适用场景

- 在单张 RTX 5090 或 Apple Silicon Mac 上本地运行编程模型
- 长上下文（210K–262K）本地代码任务推理
- 复现其公开的 SWE-bench 基准结果

## 场景标签

`推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **Deep Unified Neural Network Optimizer — turn a single NVIDIA RTX 5090 (32 GB), RTX PRO 6000 Blackwell (96 GB), Goo
> L7: **DUNNO Engine** (**Release `1.1.0`** — see `VERSIONING.md`) is a mixed-license inference engine and deployment stac
> L16: > - **Models & Drafters (downloaded separately, never bundled):** **Thinking Machines Lab** (`Inkling-2-Mini`), **I

## 星数曲线

```mermaid
xychart-beta
    title "lotar/dunno-engine 星数(近 8 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-23", "2026-12-25", "2026-12-30", "2027-01-01"]
    y-axis "stars" 76 --> 97
    line [77, 89, 91, 93, 94, 95, 96, 96]
```

2026-12-13 77 → 2027-01-01 96（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 low · 依据 README sha `54a0a6df46c7` · [字段定义](../../DATASET.md)*
