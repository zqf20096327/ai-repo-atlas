# eullm/eullm

⭐ 62 · Python · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/eullm/eullm) · [官网](https://www.eullm.eu) · 组织维护

**本地 GGUF 推理运行时：单二进制、兼容 Ollama/OpenAI API、面向 EU 合规**

面向需要数据主权与 EU AI Act 合规的用户（企业、公共部门）的本地 LLM 运行时：单个二进制覆盖 Linux/macOS/Windows，运行任意 GGUF 模型，暴露 Ollama、OpenAI、Anthropic 兼容 API（端口 11434），内置聊天 UI、Model hub 与监控面板；每个回答与决策写入本地审计轨迹，无遥测、无外部 API。特色是 /v1/systemone 决策端点（输出选项概率而不生成文本）与本地审计轨迹；配套 Forge 微调服务与 legal-it 系列模型，AGPL-3.0 另有商业许可。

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

- 单二进制运行 GGUF 模型，支持 CUDA/ROCm/Vulkan/Metal/CPU 构建
- Ollama、OpenAI、Anthropic 兼容 API，Open WebUI/LangChain/n8n 可直接对接
- /v1/systemone 决策端点：输出各选项概率，决策写入本地审计轨迹
- 内置聊天 UI、Model hub、GPU/CPU 实时监控面板

## 适用场景

- 在内网/离线环境运行 LLM，满足数据主权与 AI Act 记录要求
- 为 Open WebUI、LangChain、n8n 等现有工具提供本地模型后端
- 让小模型对工单、邮件、文档等状态做结构化决策并留痕
- 从 ARM 板到 EuroHPC 超算运行同一引擎

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  A local runtime for GGUF models: one binary for Linux, macOS and Windows, with OpenAI- and Ollama-compatible APIs.
> L165: - **A drop-in replacement.** The Ollama and OpenAI APIs on port 11434:
> L205: |**Engine**: inference, Ollama and OpenAI APIs, continuous batching, quantized KV cache, audit trail, chat UI; lla

## 星数曲线

```mermaid
xychart-beta
    title "eullm/eullm 星数(近 7 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-11", "2026-11-16", "2026-11-20", "2026-11-30", "2026-12-06"]
    y-axis "stars" 59 --> 64
    line [60, 61, 62, 63, 61, 62, 62]
```

2026-11-06 60 → 2026-12-06 62（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `c469660ac8fd` · [字段定义](../../DATASET.md)*
