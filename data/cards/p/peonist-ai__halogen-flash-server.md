# peonist-ai/halogen-flash-server

⭐ 1,709 · Shell · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/peonist-ai/halogen-flash-server) · [官网](https://peonist.ai/halogen/) · 组织维护

**在 AMD Strix Halo 上以 OpenAI/Anthropic API 本地运行 Qwen 系列模型**

针对单一 GPU（AMD Ryzen AI Max+ 395）与指定模型家族手写内核的本地推理服务器，不提供通用运行时与可移植层。以 Docker/podman 镜像分发，单端口同时暴露 OpenAI 兼容与 Anthropic Messages API，供 agent 客户端（Codex、Claude Code）调用。支持 Qwen3.8-Flash-Next、Qwen3.8-27B、Qwen4-35B-A3B，可读取 llama.cpp GGUF 文件免转换运行，另有 NPU 小模型与 Loong/Loom 程序、投机解码保证温度 0 输出与串行贪心解码逐字节一致。限制：仅在这一块硬件上运行，需设置 BIOS UMA carve-out。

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

- 单端口同时提供 OpenAI 兼容 API 与 Anthropic Messages API
- 直接读取 llama.cpp GGUF 文件，无需转换步骤
- 投机解码在温度 0 下输出与串行贪心解码逐字节一致
- 提供 llms.txt 与 AGENTS.md 供 AI agent 检索部署与调试文档

## 适用场景

- 在 Strix Halo 机器上本地部署 Qwen 系列模型给 coding agent 使用
- 用现有 GGUF 权重免转换启动推理服务
- 为多个并发会话提供长上下文本地 API 后端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **halogen™ is the fastest way to run Qwen3.8-Flash-Next on AMD Strix Halo,
> L39: OpenAI-compatible API you use. Prefill barely decays with depth: 131,072
> L103: |Clients|Codex (Responses API) · Claude Code (Messages API) · agent harnesses · sessions: keep, fork, join|

## 星数曲线

```mermaid
xychart-beta
    title "peonist-ai/halogen-flash-server 星数(近 26 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1491 --> 1728
    line [1510, 1532, 1541, 1553, 1561, 1569, 1585, 1599, 1608, 1617, 1627, 1634, 1637, 1642, 1650, 1654, 1658, 1664, 1669, 1676, 1682, 1686, 1689, 1692, 1703, 1709]
```

2026-12-02 1,510 → 2026-12-31 1,709（+199）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `eb343db19261` · [字段定义](../../DATASET.md)*
