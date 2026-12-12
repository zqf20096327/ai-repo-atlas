# OpenAgentsInc/psionic

⭐ 20 · Jai · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/OpenAgentsInc/psionic) · 组织维护

**纯 Coax 语言实现的 ML 推理与训练引擎，支持 Metal/CUDA/CPU**

Psionic 以 Coax 语言实现的机器学习推理与训练引擎，覆盖张量、自动微分、训练、推理、本地 OpenAI 兼容服务与 compute-mesh 协议，平台层提供 Metal/CUDA/CPU 的 native shims 与构建脚本。通过 git clone（含 pin 的 Coax 子模块）从源码获取，或在 GitHub Releases 下载已编译的二进制 sidecar 并以 SHA256 校验；也可作为子模块嵌入其他 Coax 工程。许可证为 Apache 2.0，仓库另含文档书卷与 protobuf schema。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Metal 4 / CUDA / CPU 三种后端的推理与训练
- 本地 OpenAI 兼容 serving（psionic-inkling-serve、psionic-ergo-metal）
- Pylon compute-mesh 协议与 protobuf schema（executor.pb 等）
- 提供编译二进制 Releases 下载与 SHA256 校验

## 适用场景

- 在 Apple Metal 或 CUDA 设备上运行本地推理服务
- 以源码子模块方式把引擎嵌入 Coax 工程
- 通过 compute-mesh 协议构建分布式计算池

## 场景标签

`推理引擎` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: **Psionic** — pure-Coax ML inference & training engine (Metal 4 / CUDA / CPU), Pylon compute-mesh protocols, local O
> L16: - `psionic/` — Core tensor/autodiff/training/inference/serving/mesh/robotics Coax libraries (`lib/`), GPU kernels (

## 星数曲线

```mermaid
xychart-beta
    title "OpenAgentsInc/psionic 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-12-04 19 → 2026-12-12 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `9eb0a870b914` · [字段定义](../../DATASET.md)*
