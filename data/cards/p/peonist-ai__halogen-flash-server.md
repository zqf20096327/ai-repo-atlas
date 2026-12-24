# peonist-ai/halogen-flash-server

⭐ 1,676 · Shell · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/peonist-ai/halogen-flash-server) · [官网](https://peonist.ai/halogen/) · 个人维护

**在 AMD Strix Halo 上本地运行 Qwen 系列模型的推理服务**

面向 AMD Ryzen AI Max+ 395（Strix Halo）平台的开源推理服务器：以容器镜像分发，针对单一 GPU 与指定模型家族（Qwen3.8-Flash-Next，另支持 Qwen3.8-27B、Qwen4-35B-A3B）编写内核，在同一端口暴露 OpenAI 与 Anthropic 兼容 API。支持投机解码（temperature 0 下输出与串行贪心解码逐字节一致）、prompt lookup、长上下文、多会话并发、llama.cpp GGUF 直接加载、NPU 小模型，以及 Flint 与 Inkling-2-Mini 预览镜像。README 提供基准数字、文档树与 AGENTS.md 部署指南。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一端口提供 OpenAI 与 Anthropic 兼容 API
- 直接读取 llama.cpp GGUF 文件，无需转换
- 投机解码在 temperature 0 下输出与串行贪心解码逐字节一致
- 支持多模型检查点（Qwen3.8-Flash-Next / Qwen3.8-27B / Qwen4-35B-A3B / Flint / Inkling-2-Mini）

## 适用场景

- 在 Strix Halo 机器上本地部署 Qwen 系列模型服务
- 为编码 agent 会话提供长上下文本地推理后端
- 通过 OpenAI/Anthropic 兼容 API 接入现有客户端（Codex、Claude Code 等）

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **halogen™ is the fastest way to run Qwen3.8-Flash-Next on AMD Strix Halo,
> L39: OpenAI-compatible API you use. Prefill barely decays with depth: 131,072
> L103: |Clients|Codex (Responses API) · Claude Code (Messages API) · agent harnesses · sessions: keep, fork, join|

## 星数曲线

```mermaid
xychart-beta
    title "peonist-ai/halogen-flash-server 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1399 --> 1701
    line [1424, 1461, 1473, 1483, 1493, 1498, 1510, 1532, 1541, 1553, 1561, 1569, 1585, 1599, 1608, 1617, 1627, 1634, 1637, 1642, 1650, 1654, 1658, 1664, 1669, 1676, 1676]
```

2026-11-25 1,424 → 2026-12-24 1,676（+252）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `36c9205e8427` · [字段定义](../../DATASET.md)*
