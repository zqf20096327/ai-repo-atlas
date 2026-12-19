# peonist-ai/halogen-flash-server

⭐ 1,654 · Shell · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/peonist-ai/halogen-flash-server) · [官网](https://peonist.ai/halogen/) · 组织维护

**在 AMD Strix Halo 上以 OpenAI/Anthropic API 运行 Qwen 模型的本地推理服务器**

面向 AMD Strix Halo（Ryzen AI Max+ 395）单机平台定制的本地 LLM 推理服务器，内核针对该 GPU 与 Qwen 模型族编写，不含通用运行时与回退路径。通过一个端口同时提供 OpenAI 兼容与 Anthropic Messages API，支持长上下文 prefill、投机解码、多会话并发（HALOGEN_KV_SLOTS）、图像输入、工具调用与 NPU 小模型，也可直接读取 llama.cpp GGUF 权重。以容器镜像分发，权重从 Hugging Face 下载。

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
- 投机解码保证 temperature 0 时输出与串行贪心解码逐字节一致
- 支持多检查点：Flash-Next、Qwen3.8-27B、Qwen4-35B-A3B 及 Flint、Inkling-2-Mini 预览
- 可直接打开 llama.cpp GGUF 权重文件，无需转换

## 适用场景

- 在 Strix Halo 机器上为编码 agent 提供本地长上下文推理后端
- 用 OpenAI 或 Anthropic 客户端接入本地部署的 Qwen 模型
- 多会话并发场景下本地服务多个 LLM 会话

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **halogen™ is the fastest way to run Qwen3.8-Flash-Next on AMD Strix Halo,
> L39: OpenAI-compatible API you use. Prefill barely decays with depth: 131,072
> L102: |Clients|Codex (Responses API) · Claude Code (Messages API) · agent harnesses · sessions: keep, fork, join|

## 星数曲线

```mermaid
xychart-beta
    title "peonist-ai/halogen-flash-server 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1373 --> 1679
    line [1398, 1407, 1412, 1417, 1424, 1461, 1473, 1483, 1493, 1498, 1510, 1532, 1541, 1553, 1561, 1569, 1585, 1599, 1608, 1617, 1627, 1634, 1637, 1642, 1650, 1654]
```

2026-11-20 1,398 → 2026-12-19 1,654（+256）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e9b2410ba14a` · [字段定义](../../DATASET.md)*
