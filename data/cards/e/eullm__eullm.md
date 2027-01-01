# eullm/eullm

⭐ 64 · Rust · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/eullm/eullm) · [官网](https://www.eullm.eu) · 组织维护

**给欧盟合规需求者：本地运行 GGUF 模型的单二进制推理运行时**

EuLLM Engine 是一个本地 GGUF 模型运行时，单二进制覆盖 Linux/macOS/Windows，提供 OpenAI、Ollama 和 Anthropic 兼容 API（端口 11434）与内置聊天界面（端口 11435）。支持 CPU/GPU（CUDA、ROCm、Vulkan、Metal）、连续批处理、KV 缓存复用、专家缓存、量化 KV cache、`eullm finetune` 本地微调，以及 `/v1/systemone` 决策端点（输出各选项概率、写入本地审计轨迹）。面向需要在自有基础设施上运行模型、无遥测无外部 API 的用户。Forge（训练/微调）已拆分至独立仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制运行任意 GGUF 模型，兼容 OpenAI/Ollama/Anthropic API
- /v1/systemone 决策端点：输出选项概率、结果可复现、写入审计轨迹
- CUDA/ROCm/Vulkan/Metal/CPU 多后端，从 ARM 开发板到 EuroHPC 超算
- 内置聊天 UI：文档附件、文件生成、模型管理、GPU 监控

## 适用场景

- 在自有服务器上运行 GGUF 模型并接入现有 OpenAI 客户端工具链
- 为需要本地审计记录的分类/路由决策调用 /v1/systemone
- 在 ARM 开发板或超算节点上部署同一套推理引擎
- 本地微调小模型并产出新 GGUF 文件

## 场景标签

`推理引擎` `微调` · 领域:训练与推理

## 证据(README 行号)

> L3:  A local runtime for GGUF models: one binary for Linux, macOS and Windows, with OpenAI- and Ollama-compatible APIs.
> L29: |EuLLM Engine|Run and deploy AI models on your own infrastructure.|

## 星数曲线

```mermaid
xychart-beta
    title "eullm/eullm 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-10", "2027-01-01"]
    y-axis "stars" 61 --> 65
    line [62, 63, 64, 64]
```

2026-12-03 62 → 2027-01-01 64（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `72e457175b70` · [字段定义](../../DATASET.md)*
