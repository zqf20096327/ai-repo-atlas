# peonist-ai/halogen-flash-server

⭐ 1,669 · Shell · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/peonist-ai/halogen-flash-server) · [官网](https://peonist.ai/halogen/) · 组织维护

**在 AMD Strix Halo 上以 OpenAI/Anthropic API 运行 Qwen 系列模型的本地推理服务器**

面向单一 GPU（AMD Strix Halo / Ryzen AI Max+ 395）与 Qwen 模型族的专用推理服务器：每个内核针对该 GPU 与模型族编写，不提供通用运行时与可移植层。以 OpenAI 兼容 API 与 Anthropic Messages API 在同一端口提供服务，支持投机解码且声明温度 0 时输出与串行贪心解码逐字节一致，支持长上下文、多会话并发（KV 槽位配置）、图像输入与 GGUF 直接读取。以容器镜像分发，权重从 Hugging Face 下载；仅运行于该一型硬件。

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

- 同一端口提供 OpenAI 兼容 API 与 Anthropic Messages API
- 支持 llama.cpp GGUF 文件直接运行，无需转换
- 支持多会话并发（HALOGEN_KV_SLOTS，最多 64 流）与磁盘 prompt 缓存
- 提供 llms.txt 与 AGENTS.md 供 AI agent 部署与调试

## 适用场景

- 在 Strix Halo 机器上本地部署 Qwen 模型供 coding agent 调用
- 用 Codex 或 Claude Code 等客户端接入本地长上下文推理服务
- 同时服务多个 agent 会话并按槽位控制并发

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **halogen™ is the fastest way to run Qwen3.8-Flash-Next on AMD Strix Halo,
> L39: OpenAI-compatible API you use. Prefill barely decays with depth: 131,072
> L115: podman run --rm -p 8731:8731 \

## 星数曲线

```mermaid
xychart-beta
    title "peonist-ai/halogen-flash-server 星数(近 26 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 1392 --> 1694
    line [1417, 1424, 1461, 1473, 1483, 1493, 1498, 1510, 1532, 1541, 1553, 1561, 1569, 1585, 1599, 1608, 1617, 1627, 1634, 1637, 1642, 1650, 1654, 1658, 1664, 1669]
```

2026-11-23 1,417 → 2026-12-22 1,669（+252）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `afe46fb91f51` · [字段定义](../../DATASET.md)*
