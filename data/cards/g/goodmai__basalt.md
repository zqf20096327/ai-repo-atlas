# goodmai/basalt

⭐ 56 · Swift · MIT · 推送 2026-12-31 · [GitHub](https://github.com/goodmai/basalt) · [官网](https://bas-alt.vercel.app) · 组织维护

**把 Mac 变成本地 LLM 服务器的 Swift 推理服务端**

面向 Apple Silicon 的本地推理服务端：单个 Swift 6.4 二进制同时提供 OpenAI API、Anthropic API 与 MCP 三种接口，使 Claude Code 等编码代理可直接连接本地模型。除推理外还包含量化、LoRA 训练、多模型 compose 编排、模型 X-Ray 观测工具与原生 macOS 应用，运行时不依赖 Python，默认不使用云端。模型权重从 Hugging Face 或 ModelScope 获取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制同时提供 OpenAI API、Anthropic API 与 MCP 三种接口
- 支持量化与 LoRA/PV-MACaQ 训练及多模型 compose 编排
- 运行时无 Python 依赖，默认本地运行不调用云端
- 支持加载 mlx-community 及 goodmai 发布的 LLM/VLM 权重

## 适用场景

- 在 Mac 上本地部署开放权重模型并通过 OpenAI 兼容接口调用
- 把 Claude Code 等编码代理指向本地模型运行
- 同时运行多个模型并统一编排配置

## 场景标签

`推理引擎` `微调` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: > Serve, train, quantize, compose and dissect open LLMs, VLMs, image/video/music DiTs, segmentation, neural TTS, ASR
> L58: **Five things in one repo:** a local inference server speaking OpenAI/Anthropic/MCP, universal any-to-any quantizat
> L67: |Connect an application or coding agent|REST API for OpenAI and Anthropic clients, integrations for MCP over standa

## 星数曲线

```mermaid
xychart-beta
    title "goodmai/basalt 星数(近 20 点)"
    x-axis ["2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 7 --> 60
    line [11, 16, 17, 18, 20, 21, 25, 27, 31, 35, 36, 40, 46, 48, 50, 51, 53, 54, 56, 56]
```

2026-12-06 11 → 2027-01-01 56（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `3156b7b7c13d` · [字段定义](../../DATASET.md)*
