# peonist-ai/halogen-flash-server

⭐ 1,682 · Shell · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/peonist-ai/halogen-flash-server) · [官网](https://peonist.ai/halogen/) · 组织维护

**在 AMD Strix Halo 上以 OpenAI/Anthropic API 本地运行 Qwen 模型的推理服务器**

针对 AMD Strix Halo（Ryzen AI Max+ 395）单一定制内核的本地推理服务器，运行 Qwen3.8-Flash-Next、Qwen3.8-27B、Qwen4-35B-A3B 等模型，通过一个端口同时提供 OpenAI 与 Anthropic 兼容 API。README 声明无通用运行时层与回退路径，仅在指定 GPU 上运行；支持投机解码的贪心一致性保证、llama.cpp GGUF 直接读取、NPU 小模型、多会话并发（HALOGEN_KV_SLOTS）与 Loom 程序。仅支持这一块硬件，需调整 BIOS 显存划分。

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

- 一个端口同时提供 OpenAI 兼容与 Anthropic 兼容 API
- 可直接读取 llama.cpp GGUF 检查点，无需转换
- 支持 Qwen3.8-Flash-Next、Qwen3.8-27B、Qwen4-35B-A3B 及 NPU 小模型
- 投机解码在贪心温度 0 下输出与串行解码字节一致

## 适用场景

- 在 Strix Halo 机器上通过 OpenAI API 给编码 agent 提供长上下文本地后端
- 让 Claude Code 或 Codex 指向本地模型服务
- 单机多会话并发提供 Qwen4-35B-A3B 推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **halogen™ is the fastest way to run Qwen3.8-Flash-Next on AMD Strix Halo,
> L78: Since 0.7.0 the engine also opens a **llama.cpp GGUF** of this model directly:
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `60db8b429ff2` · [字段定义](../../DATASET.md)*
