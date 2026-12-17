# peonist-ai/halogen-flash-server

⭐ 1,642 · Shell · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/peonist-ai/halogen-flash-server) · [官网](https://peonist.ai/halogen/) · 组织维护

**在 AMD Strix Halo 上以 OpenAI/Anthropic API 运行 Qwen3.8 系列的本地推理服务器**

针对单一 GPU（AMD Ryzen AI Max+ 395/Strix Halo）与特定模型家族手写内核的推理服务器，提供 OpenAI 兼容 API 与 Anthropic Messages API；主打 agent 长会话场景的首 token 延迟与 prefill 速度，附带投机解码输出一致性保证、4.16 bpw 量化检查点、GGUF 直接读取、NPU 小模型服务，以及 Qwen4-35B-A3B 多会话并发。通过 Docker/podman 镜像分发，权重从 Hugging Face 下载；仅支持这一类硬件，无通用移植层。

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

- 针对单一 GPU 与模型家族编写内核，无通用运行时与回退路径
- 同一端口提供 OpenAI 兼容 API 与 Anthropic Messages API，面向 coding agent 客户端（Codex、Claude Code）
- 温度 0 下输出与串行贪心解码逐字节一致的投机解码保证
- 可直接读取 llama.cpp GGUF 文件，并提供 `halogen quant` 量化自有微调

## 适用场景

- 在 Strix Halo 机器上本地为 coding agent 提供长上下文模型后端
- 用 OpenAI 兼容客户端接入本地 Qwen3.8 系列模型
- 在同一台机器上以 64 路并发会话服务 Qwen4-35B-A3B

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L9: Every kernel is written for this one GPU and this one model family. No
> L102: |Clients|Codex (Responses API) · Claude Code (Messages API) · agent harnesses · sessions: keep, fork, join|
> L115: podman run --rm -p 8731:8731 \

## 星数曲线

```mermaid
xychart-beta
    title "peonist-ai/halogen-flash-server 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 1356 --> 1668
    line [1382, 1390, 1398, 1407, 1412, 1417, 1424, 1461, 1473, 1483, 1493, 1498, 1510, 1532, 1541, 1553, 1561, 1569, 1585, 1599, 1608, 1617, 1627, 1634, 1637, 1642]
```

2026-11-18 1,382 → 2026-12-17 1,642（+260）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `df04afaf4367` · [字段定义](../../DATASET.md)*
