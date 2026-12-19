# lotar/dunno-engine

⭐ 93 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/lotar/dunno-engine) · 个人维护

**面向 RTX 5090/RTX PRO 6000/Colab G4/Apple Silicon 的本地 LLM 推理引擎**

开源推理引擎与部署栈，fork 自 TensorFold，通过推理时工程（解码、KV 长程记忆、投机执行、服务优化）在单卡或 Apple Silicon 上本地运行代码模型，无需微调或 LoRA。默认单权重 Inkling-2-Mini-Derisked（17.6B/5.4B 激活 NVFP4 MoE，262K 上下文，DFlash2 投机解码），Apple Silicon 另支持 Qwen4-35B-A3B-NVFP4 等模型。内置 dunno_proxy 代理，文档给出 SWE-bench Pro V2 与 pi20-bench 复现命令。硬件限定 CUDA SM120、Colab G4 与 Metal 4。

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

- 单权重 Inkling-2-Mini-Derisked（17.6B/5.4B 激活 NVFP4 MoE，262,144-token 上下文）
- DFlash2 + Suffix-Lookup 混合投机解码，默认 0 B 推理 SSD 写入
- 支持 CUDA SM120、Colab G4 与 Apple Silicon Metal 4 多平台
- 附 dunno_proxy（210K 上下文压缩、共识模式等配置）

## 适用场景

- 在单张 RTX 5090 或 RTX PRO 6000 上本地跑 262K 上下文的代码模型
- 在 Apple Silicon Mac 上通过 Metal 4 运行多个 NVFP4 模型
- 用 Google Colab G4 复现其基准测试流程

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: **DUNNO Engine** (**Release `1.0.2`** — see `VERSIONING.md`) is an open-source inference engine and deployment stack
> L11: > - **TensorFold** by **Ash Hart** (@ashhart · @ashxhart) and the TensorFold contributors — CUDA SM120 base via **J

## 星数曲线

```mermaid
xychart-beta
    title "lotar/dunno-engine 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19"]
    y-axis "stars" 76 --> 94
    line [77, 89, 91, 93, 93]
```

2026-12-13 77 → 2026-12-19 93（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `07d81295895b` · [字段定义](../../DATASET.md)*
