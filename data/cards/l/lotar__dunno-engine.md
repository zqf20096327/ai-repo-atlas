# lotar/dunno-engine

⭐ 96 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/lotar/dunno-engine) · 个人维护

**面向个人硬件的本地 LLM 推理引擎与部署栈**

DUNNO Engine 是构建于开源 TensorFold 之上的推理引擎与部署栈，目标是在单卡 NVIDIA RTX 5090/RTX PRO 6000、Google Colab G4 或 Apple Silicon（Metal 4）上运行本地编码模型，默认 262K 上下文且关闭 KV/prompt-cache 磁盘落盘。核心机制包括 DFlash2 + Suffix-Lookup 混合投机解码、dunno_proxy 代理模式（上下文压缩、reasoning 配置）、可选 O(1) KV 压缩补丁。采用混合许可：Apache-2.0 上游与 2026-12-19 前代码，此后新增贡献为 source-available 的 MITNC-1.0；模型权重单独下载、不捆绑。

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

- 支持 CUDA SM120（RTX 5090/RTX PRO 6000/Colab G4）与 Apple Silicon Metal 4 双平台
- DFlash2 + Suffix-Lookup 混合投机解码，单一权重 Inkling-2-Mini-Derisked（17.6B 总参/5.4B 激活 NVFP4 MoE）
- dunno_proxy 代理模式：上下文压缩到 210K token 上限与守卫配置
- v1.2.0 提供可选 O(1) KV 压缩（--kv-compress/--horizon-kv，默认关闭）

## 适用场景

- 在单张 RTX 5090 上以全上下文本地运行编码模型
- 在 Apple Silicon Mac 上通过 Metal 4 运行多个 NVFP4 模型
- 通过代理模式做长上下文推理时的 KV 显存控制

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Deep Unified Neural Network Optimizer — turn a single NVIDIA RTX 5090 (32 GB), RTX PRO 6000 Blackwell (96 GB), Goo
> L7: **DUNNO Engine** (**Release `1.2.0`** — see `VERSIONING.md`) is a mixed-license inference engine and deployment stac

## 星数曲线

```mermaid
xychart-beta
    title "lotar/dunno-engine 星数(近 8 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-23", "2026-12-25", "2026-12-30", "2027-01-02"]
    y-axis "stars" 76 --> 97
    line [77, 89, 91, 93, 94, 95, 96, 96]
```

2026-12-13 77 → 2027-01-02 96（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 low · 依据 README sha `a463df6dd407` · [字段定义](../../DATASET.md)*
