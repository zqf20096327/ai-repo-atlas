# peonist-ai/halogen-flash-server

⭐ 1,703 · Shell · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/peonist-ai/halogen-flash-server) · [官网](https://peonist.ai/halogen/) · 组织维护

**面向 agent 的 AMD Strix Halo 单机本地 LLM 推理服务器**

针对 AMD Strix Halo（Ryzen AI Max+ 395）单块 GPU 与特定模型家族手写内核的本地推理服务器，无通用运行时与可移植层。通过一个端口同时提供 OpenAI 兼容 API（含 Responses）与 Anthropic Messages API，支持 Qwen3.8-Flash-Next、Qwen3.8-27B、Qwen4-35B-A3B 及 NPU 小模型，可读取 llama.cpp GGUF 文件，提供投机解码输出一致性保证、量化检查点工具、Loom 程序与 /metrics 监控端点。以容器镜像分发，要求设置 BIOS UMA carve-out 使用主机内存。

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
- 针对单一 GPU 与模型家族手写内核，无通用运行时与回退路径
- 可直接读取 llama.cpp GGUF 权重文件，无需转换
- 投机解码在 temperature 0 下输出与串行 greedy 字节一致

## 适用场景

- 在 Strix Halo 机器上为 coding agent 提供长上下文本地推理
- 为需要 OpenAI 与 Anthropic 双协议的客户端统一提供模型服务
- 用自有微调模型生成量化检查点后本地部署

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: **halogen™ is the fastest way to run Qwen3.8-Flash-Next on AMD Strix Halo,
> L39: OpenAI-compatible API you use. Prefill barely decays with depth: 131,072
> L103: |Clients|Codex (Responses API) · Claude Code (Messages API) · agent harnesses · sessions: keep, fork, join|

## 星数曲线

```mermaid
xychart-beta
    title "peonist-ai/halogen-flash-server 星数(近 26 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 1478 --> 1723
    line [1498, 1510, 1532, 1541, 1553, 1561, 1569, 1585, 1599, 1608, 1617, 1627, 1634, 1637, 1642, 1650, 1654, 1658, 1664, 1669, 1676, 1682, 1686, 1689, 1692, 1703]
```

2026-12-01 1,498 → 2026-12-30 1,703（+205）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4f10deaf7011` · [字段定义](../../DATASET.md)*
