# lotar/dunno-engine

⭐ 91 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/lotar/dunno-engine) · 个人维护

**在单卡 RTX 5090/RTX PRO 6000/M 系 Mac 上以 262K 上下文本地推理代码 LLM**

开源 LLM 推理引擎与部署栈，从 TensorFold fork 而来，围绕单权重模型 Inkling-2-Mini-Derisked（17.6B/5.4B 激活 NVFP4 MoE）提供 262,144 上下文推理；机制包括 DFlash2 + Suffix-Lookup 混合投机解码、KV 缓存与持久化 NVMe 缓存、dunno-proxy 代理层（默认最小模式与可选共识模式），暴露 OpenAI 兼容端点。模型从 Hugging Face 单独下载；CUDA 侧经 Docker 容器部署，macOS 侧原生构建；README 另报告 SWE-bench 与本地编码评测结果。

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

- DFlash2 + Suffix-Lookup 混合投机解码与 KV 缓存/持久化 NVMe 缓存
- dunno-proxy 代理层：默认最小模式，可切换 4 层 Quorum-2 共识模式
- 默认 0 B SSD 写入，262K 全上下文推理
- 多模型 Apple Silicon Metal 支持（Qwen4-35B-A3B-NVFP4、Cyber-Frost-35B-NVFP4）

## 适用场景

- 在没有云 API 的本机 GPU 上跑 262K 上下文的代码模型
- 给 Claude Code/Codex/OpenHands 等客户端接一个本地 OpenAI 兼容端点
- 在 Colab G4 或 Apple Silicon 上复现 README 的编码评测

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: **DUNNO Engine** (**Release `1.0.0`** — see `VERSIONING.md`) is an open-source inference engine and deployment stack
> L44: ## Quick Start — Pick Your Platform
> L125: Point **Claude Code**, **Pi**, **Codex**, **mini-swe-agent**, **OpenHands**, or `curl` at your Proxy Mode endpoint

## 星数曲线

```mermaid
xychart-beta
    title "lotar/dunno-engine 星数(近 4 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 76 --> 92
    line [77, 89, 91, 91]
```

2026-12-13 77 → 2026-12-16 91（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `0bc7533e9b88` · [字段定义](../../DATASET.md)*
